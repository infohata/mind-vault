# The maintenance-script contract

**When this fires**: any shell script that mutates a live host — fleet config
remediation, login-path changes, service tuning, firewall edits. The contract
makes the script safe to hand to a tired operator (or a future you) who runs
it without re-reading the source.

## Mode surface

| Mode     | Flag        | Behavior                                                                                                                                |
| -------- | ----------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| DRY-RUN  | *(default)* | Read-only. Measures current state, prints the per-target plan. Running with no args must be safe against production.                      |
| Apply    | `--apply`   | Mutating. For risky changes, per-target (`--apply --host <name>`), never fleet-wide in one invocation.                                    |
| Verify   | `--verify`  | Proves the **effect** the fix targets — never "it ran".                                                                                   |
| Revert   | `--revert`  | Undo, where the change is meaningfully reversible (restore the `.bak`, re-enable the line). Omit when revert is a different procedure.    |
| Check    | `--check`   | CI-style staleness probe: exit 0 = posture holds on all targets, non-zero = drift. Suitable for cron/pipeline scheduling.                 |

```text
✅ DO:   --verify re-measures the symptom: time a fresh, un-multiplexed SSH login
         and assert it's back under the threshold the fix promised.
❌ DON'T: --verify greps for the config line --apply wrote. That proves the script
         executed, not that the fault is gone — config can be present and inert
         (wrong file order, service not reloaded, fault cause elsewhere).
```

**Poll the served effect; don't one-shot it.** When `--apply` ends in a *graceful*
reload (`systemctl reload`, `nginx -s reload`, any drain-then-swap) or any change
that takes effect with eventual-consistency lag, the old state can still answer for
a window after the command returns 0 — old workers finish in-flight requests on the
*previous* config before the new ones take over. A single probe fired immediately
after the reload can read the **pre-change** state and report a false failure (or, in
`--apply`, abort a later step that depended on the effect being live). Poll until the
effect is observed or a bounded timeout elapses:

```bash
MAX_TRIES="${MAX_TRIES:-15}"; POLL_S="${POLL_S:-2}"
echo "polling for the new state (up to $(((MAX_TRIES-1)*POLL_S))s) …"   # a wait announces itself
for attempt in $(seq 1 "$MAX_TRIES"); do
    if probe_shows_new_state; then ok=1; break; fi    # measure the SERVED state
    echo "  $(((attempt-1)*POLL_S))s: not live yet"
    if [ "$attempt" -lt "$MAX_TRIES" ]; then sleep "$POLL_S"; fi
done
[ "${ok:-0}" = 1 ] || { echo "effect not live after $(((MAX_TRIES-1)*POLL_S))s" >&2; exit 1; }
echo "new state live"
```

The drain window scales with how much the daemon reloads — a proxy with hundreds of
vhosts (config re-parse + name-hash rebuild) can take several seconds to fully cut
over. One-shot probing is the classic intermittent false-negative on busy hosts.

**A reload that keeps its PID cannot be proven by the PID.** php-fpm reloads by re-executing its
master in place (`USR2`), so the service's MainPID is the same before and after, and "the PID
changed" never fires. Gate a reload on "the same master, and every worker started after the
apply". Read the workers' start times from `ps -o pid,lstart --ppid <master>`. The same pool had
another trap that a reload hid: `pm.max_requests` was commented out, which means 0, which means
workers never recycle. Each reload freed the leaked memory, so the drift looked fixed and came
back within the minute. Test a pool file without privilege, with the real binary and a throwaway
main config that includes only the new pool (`php-fpm -tt -y <tmp>/php-fpm.conf`).

## The interactive precondition-acknowledgement gate

When a script's safe operation depends on **operator-side** preconditions the
script cannot check itself — break-glass/console access verified working
today, a second held SSH session open on each target, a backup taken off-box —
the script must **block** on explicit confirmation **before the first
connection or mutation**:

```bash
confirm_preconditions() {
    # Escape hatch ONLY if unattended use is a designed mode of this script.
    [ "${ALLOW_UNATTENDED:-0}" = "1" ] && return 0
    cat <<'EOF'
PRECONDITIONS — confirm each before this script touches any host:
  [ ] A second SSH session to each target is open and STAYS open until post-checks pass.
  [ ] Out-of-band (console/break-glass) access is verified working TODAY, not "should work".
  [ ] A copy of every file this run edits exists OFF the target.
Type 'yes' to proceed (anything else aborts):
EOF
    local ans
    read -r ans </dev/tty
    [ "$ans" = "yes" ] || { echo "Aborted: preconditions not acknowledged." >&2; exit 1; }
}
```

Three load-bearing rules:

1. **Gate before the first connection or mutation.** A checklist printed while
   the action already runs is decoration, not a gate — this exact failure
   shipped once: the checklist printed post-factum and scrolled by mid-apply,
   acknowledged by nobody. The gate's value is the forced pause *before*
   anything irreversible.
2. **Read from `/dev/tty`, not stdin.** Evidence-log wrappers (next section)
   redirect stdout/stderr through `tee`, and callers often redirect stdin too;
   a bare `read ans` then EOFs instantly or eats piped input and the "gate"
   silently passes. `/dev/tty` reaches the operator's terminal regardless of
   stdio plumbing — and fails loudly when there is no terminal, which is
   correct: an unattended run that hits the gate *should* die unless
   unattended operation was designed in (the env hatch above).
3. **Require the literal `yes`.** Not `y`, not Enter. The token cost is the
   point — it defeats reflex-Enter.

## One target at a time for risky mutations

Never loop a whole fleet through a login-path, PAM, or firewall change in one
`--apply`. Apply to one host, run the post-check (fresh login from a *new*
connection), only then proceed.

```text
✅ DO:   ./remediate.sh --apply --host alpha   # verify, then beta, then ...
❌ DON'T: for h in $(cat hosts.txt); do ./remediate.sh --apply --host "$h"; done
         A bad change now locks you out of N hosts instead of one — and the
         held-session safety net only realistically covers the host you're watching.
```

## Idempotency: safe re-run + no-op fast path

Detect desired state **first**; if already applied, print
`already applied — nothing to do` and exit 0 before any backup/mutation
machinery runs. Re-running a completed rollout must be boring. This also makes
`--apply` resumable mid-fleet after an interruption.

## The revert is the riskiest code in the script

Across one month of maintenance scripts, the defects reviews found were mostly in the rollback,
the interrupt handling and the undo, not in the apply. The apply runs once and gets watched. The
revert runs on a bad day, from a state nobody tested. The recurring shapes:

- **The second run records the new state as the old one.** A script that stopped containers
  recorded each one's restart policy before setting it to `no`. When it ran a second time, it
  recorded `no` as the old policy, so a rollback would have brought the containers back without
  their restart rule. Record the old state only when no record exists, and refuse to overwrite
  one.
- **A backup taken before the checks.** A run that was then refused left a backup behind, and
  that backup blocked the rollback of an earlier, real run. Take the backup after every check has
  passed, just before the first write.
- **An undo that cannot finish reports "undone".** Make the revert idempotent per item, so a
  second `--revert` after a partial one can complete. Report each item as restored, already
  restored, or KEPT with the reason, and exit non-zero while anything is KEPT.
- **A generated restore deletes the only copy.** A restore script removed the files the apply had
  created. One of those files had been half-written and was the only copy left. The rule: record
  which files THIS run creates; remove each one only while an identical source still exists
  (`cmp -s`, not "a file exists there"); otherwise print KEPT and exit non-zero. Restore a
  pre-existing directory's owner and mode only if nothing was kept in it.
- **Test the revert where it will really run**: after the last step of the whole procedure, not
  only straight after `--apply`, because later steps change what the revert finds.

## `$HERE`-relative defaults

```bash
HERE="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
HOSTS_FILE="${HOSTS_FILE:-$HERE/hosts.txt}"
PAYLOAD="${PAYLOAD:-$HERE/payload.sh}"
```

Siblings resolve relative to the *script*, not the caller's cwd — the script
survives being invoked from anywhere. Corollary: the defaults **re-anchor when
the script is relocated**, so a post-move smoke test must execute past the
preflight (a `--help` run proves nothing about sibling resolution).

**A script fed on stdin has no file behind `$0`.** A host script installed
itself with `install -m 0755 "$0" /usr/local/sbin/<name>`. An ad-hoc runlist
ran it as `… | ssh host 'sudo bash -s -- --apply'`, where `$0` is `bash` and
`BASH_SOURCE[0]` is empty. `--apply` died at "cannot install", but only *after*
it had rewritten the managed file. That was harmless only because the content
happened to be identical. The project's own rollout driver copied the file to
the box first; the runlist skipped that step. `$HERE` breaks the same way:
`dirname ""` is `.`, so the siblings silently resolve against the caller's cwd.

A script that copies itself or reads siblings refuses stdin execution
**before its first write**:

```bash
[ -f "${BASH_SOURCE[0]:-}" ] || { echo "run me from a file: copy me to the box first (bash -s is unsupported)" >&2; exit 2; }
```

Runlists for such scripts use the copy-then-run path (`scp` then `ssh … sudo
/path/to/script --apply`), never `bash -s`.

## Evidence logs

```bash
LOG="$HERE/run-$(date -u +%Y%m%dT%H%M%SZ).log"   # *.log is git-ignored
exec > >(tee -a "$LOG") 2>&1
echo "== $0 mode=$MODE started $(date -u -Is) =="
```

Every run leaves a timestamped transcript next to the script — the paper trail
for "what exactly did the rollout do on host N". **This wrapper is why the
precondition gate must read `/dev/tty`**: after the `exec`, stdio is owned by
the log plumbing.

**Keep the full stream in the log; filter known-benign floods off the terminal.**
A validator or reload that emits *one benign warning per managed item* (a config
test on a host with hundreds of vhosts, a linter walking thousands of files) can dump
hundreds of lines into the operator's scrollback in a single step — blowing the
terminal buffer and burying the real errors. Don't suppress at the source (you lose
the evidence) and don't let it flood the operator. Tee the **full** stream to the log,
but filter the *named, known-benign* lines off the terminal only:

```bash
# one benign warning per vhost (deprecation notes, hash-size tuning) drowns real errors
readonly NOISE='directive is deprecated|could not build optimal .*_hash|conflicting server name'
exec > >(tee -a "$LOG" | grep --line-buffered -vE "$NOISE") 2>&1
```

The log keeps everything; the terminal shows only what the operator must act on.
Filter by an explicit allow-known-benign list (real errors still surface) — never a
blanket `2>/dev/null`.

**A prompt must never pass through the filter.** A runlist ran a driver script that
asks for a sudo password with `read -rsp`, and shortened the paste with
`./driver.sh --apply 2>&1 | grep -E 'OK|FAIL|changed'`. `read -p` writes its prompt
to **stderr**, so `2>&1` sent it into `grep`, which dropped it. The operator saw
nothing and asked whether the run was stuck; typing the password blind worked. The
wrapper above has a quieter form of the same bug: a prompt has no trailing newline,
and `grep --line-buffered` emits only complete lines, so the prompt sits in grep's
buffer until the operator presses Enter.

- **In a runlist, filter stdout only**: `./driver.sh --apply | grep -E '…'` leaves
  stderr, and with it every prompt, on the terminal. Never put `2>&1 |` in front of
  a step that can prompt.
- **In a script, talk to the terminal directly**, as the precondition gate does:
  `read -rsp 'sudo password: ' pw </dev/tty 2>/dev/tty; echo >/dev/tty`. The prompt
  then bypasses the `exec` plumbing and every caller-side pipe.

## A wait announces itself

**When this fires**: any wait in something a human runs and watches — a runlist
block, an `--apply`/`--verify` script, a deploy step — whether it is a bare `sleep`,
a polling loop, or a wait buried inside a script (for processes to end, a reload to
take, a launcher to appear). The operator sees only the output, and a silent pause
looks exactly like a hung ssh, `sudo` or `docker` call. They start doubting a step
that worked, and may interrupt it halfway through.

Every wait prints three things: **what** it waits for, **how long** it may take, and
**that it finished**.

```bash
# short (≤ 30 s): announce + done
echo "waiting 20 s for the workers to drain …"; sleep 20; echo "done waiting"

# longer: a countdown — redraw one line on a terminal, one line per tick when piped
for i in $(seq 90 -10 10); do
    if [ -t 1 ]; then printf '\rwaiting %3ss for the reload to settle … ' "$i"
    else echo "waiting ${i}s more for the reload to settle …"; fi
    sleep 10
done
[ -t 1 ] && echo; echo "done waiting"

# polling: target + timeout up front, progress at a steady interval, not only the result
echo "waiting up to 120 s for the old workers to exit …"
for t in $(seq 0 10 120); do
    n=$(pgrep -cx old-worker || true)
    [ "$n" -eq 0 ] && { echo "all exited after ${t}s"; break; }
    echo "  ${t}s: $n still running"
    if [ "$t" -lt 120 ]; then sleep 10; fi    # no sleep past the deadline
done
[ "$n" -eq 0 ] || { echo "$n still running after 120 s" >&2; exit 1; }
```

```text
✅ DO:   ./stack.sh --apply reload
         echo "waiting 90 s for the reload to take effect …"; sleep 90; echo "done waiting"
         curl -s …/query | python3 -c …
❌ DON'T: ./stack.sh --apply reload; sleep 90; curl -s …/query | python3 -c …
         — the last visible line is the reload's, then 90 silent seconds. Observed
         2026-10-26: "the reload is still running (hanged?)", then "oh, finished".
```

**A `\r`-only redraw is silent through a line filter.** Under the
[evidence-log wrapper](#evidence-logs) stdout is a pipe, and the filtered form's
`grep --line-buffered` releases nothing until a newline arrives, so the whole
countdown would surface in one burst at the end. That is why the countdown
redraws only when `[ -t 1 ]` and otherwise prints a newline-terminated line per
tick. A wait also ends at its stated limit: skip the sleep after the last check,
or a "120 s" wait takes 130 s and reports a stale count.

## Alarm words are for alarms

A deploy script printed a dot every 15 s while it waited, then stopped the dot printer once the
deploy had finished. The operator's window showed `.......Terminated`. The deploy was fine and every
check after it passed, but the operator read that word as "the deployment was killed" and stopped to
find out why. The likely next move, a re-run or a rollback on a healthy host, is worse than the
message.

**The rule:** in output an operator watches live, words such as *terminated*, *killed*, *aborted*,
*failed*, *error* and *fatal* appear only when something went wrong and the operator should care.
Routine clean-up is silent or says what happened in calm words ("waiting is over: the deploy
finished"). Real failures keep their strong words. The point is that those words still mean
something.

The word above came from bash, not from the script. In `while sleep 15; do printf .; done &`, the
`sleep` is a foreground child of the background subshell. When clean-up kills that `sleep`, the
subshell reports it on **its own** stderr, which `2>/dev/null` on the `kill` and `wait` lines does
not cover. Redirect the background group itself:

```bash
# ❌ DON'T: can print "Terminated" at the moment the work succeeds
while sleep 15; do printf .; done & HB=$!

# ✅ DO: the heartbeat's own stderr is silenced; the deploy's stderr is not
{ while sleep 15; do printf .; done; } 2>/dev/null & HB=$!
# … the real work …
pkill -P "$HB" 2>/dev/null; kill "$HB" 2>/dev/null; wait "$HB" 2>/dev/null
echo; echo "waiting is over: the deploy finished"
```

It is a race, so one clean run proves nothing. On bash 5.2.37 the first form printed the word in 11
of 20 runs, and in 20 of 20 with a 10 ms pause between `pkill` and `kill`; the second form printed it
in 0 of 20. Silence only the heartbeat. Never put `2>/dev/null` on the real work to get a quiet
window, because that hides the errors the strong words are for.

## A recovery recipe must be RUNNABLE in the session that prints it

A guard's entire value is the recipe it hands over. Its characteristic failure is not being wrong
about the diagnosis — it is being **plausible but unusable**: advice that reads correctly, gets
copy-pasted at the worst possible moment, and fails. Every instance below shipped, was reviewed, and
still had to be found by executing it:

- **Wrong identity.** A script that guards `[ "$(id -u)" -ne 0 ]` — i.e. *knows* it is unprivileged —
  then emits `sudo rm -rf …`. If that account has no sudo (the usual case for a rootless service
  account), the recipe cannot run where it is printed. Say **where**: *"run this from a separate
  operator login, not this session."* Note `sudo -iu <svc> … && sudo …` does not rescue it — the
  second `sudo` runs in the pre-`sudo` session.
- **Wrong state.** `git restore <file>` cannot clear a **staged addition** (`A` in porcelain): the
  path is not in `HEAD`, so there is nothing to restore it to. It needs `git restore --staged` **and**
  `rm`. Emitting the generic recipe for an `A` entry sends the operator in a circle.
- **Not a pathspec.** Porcelain renders a rename as `old -> new` — a *description*. Splice it into a
  recipe and it fails shape-dependently: `pathspec '->' did not match` (after a `--` separator),
  `unknown switch '>'` (without one), or — pasted unquoted into an interactive shell — `>` becomes a
  redirect and **clobbers a file named `new`** before git even runs.
- **Actively destructive.** Unmerged entries (`DD/AU/UD/UA/DU/AA/UU`) match naive "is it added?" /
  "is it modified?" tests, so an unresolved merge gets offered the generic unstage-then-restore pair:
  `git restore --staged` silently collapses the conflict entry (exit 0), and the follow-up
  `git restore` then **overwrites** the in-progress resolution. (A bare `git restore` alone fails
  safe — `error: path 'x' is unmerged` — it is the pair that destroys.) Worse than useless: harmful
  if obeyed.

Two habits prevent the whole class:

1. **Classify before advising, and refuse when no single command fits.** Partition state into buckets
   and give each its own recipe — or explicitly *none*, with the reason. "No recipe is offered on
   purpose: no single command undoes a rename; finish or abort the merge first" is a better output
   than a fabricated command. Silence beats a plausible wrong answer.
2. **Execute the recipe you emit, against real state.** Reasoning about a format's documentation does
   not catch these; a throwaway fixture exercising every status/edge simultaneously does. `eval` the
   emitted string in a scratch repo and assert the tool accepts it.

### Parse structured tool output by its documented COLUMNS, not by whitespace fields

`git status --porcelain` is `XY PATH` — two status characters, **no separator between them**, path at
column 4. `awk`'s default splitting also strips leading whitespace, so ` M path` yields `$1 == "M"`
(fine) but `AM path` yields `$1 == "AM"`, matching neither an `== "A"` nor an `== "M"` test and
falling silently into whichever bucket is the default. Use `substr($0,1,1)` / `substr($0,4)`. Column
parsing also keeps renames whole and survives paths containing spaces, which `$2` truncates.

Then **do not undo it downstream**: an unquoted `$paths` re-splits on `IFS` at the point it reaches
the operator. Split on newline into an array (`mapfile -t arr < <(…)`) and expand quoted. And do not
re-quote what the tool already quoted — porcelain C-quotes paths that need it (`"dir with space/f"`),
and those double quotes are already valid shell; running them through `printf %q` escapes the tool's
own quotes into a pathspec it can never match.

## A generated artifact on a fixed path outlives the code that generated it

A script that emits a runnable artifact (`--emit-setup`-style: bake the environment's real values into
a self-contained script, hand it to an operator to run as root) is a good pattern — it removes
placeholder-substitution errors and multi-line copy-paste across a privilege hop. It has two failure
modes, both of which look like success:

- **Staleness.** The artifact is a *snapshot*. When the checkout gains a new step, the copy sitting in
  `/tmp` from last month happily applies everything *except* it, exits 0, and prints a plausible
  summary — the missing section is the only tell, and only if you know to look for it. Stamp the
  artifact with the commit it was generated from and have it **warn at run time** when the checkout has
  since moved. Warn, don't hard-fail: the checkout may legitimately have advanced after a deliberate
  emit, and refusing to run is worse than saying so.
- **Foreign ownership.** A fixed per-project path (`/tmp/<proj>-setup.sh`) is a *shared* name. Another
  account — an audit/read-only user, a colleague, a prior session — may already own it, and the write
  then dies with a bare `Permission denied` from the redirect, with nothing pointing at why. Worse,
  the artifact is run **as root**, and an account that pre-creates that name (or a symlink at it) in
  world-writable `/tmp` chooses what root runs; a per-user name (`/tmp/<proj>-setup-$(id -un).sh`) is
  just as guessable. Default to a path under the operator's **own home** (or a fresh `mktemp -d`),
  per [CLEANUP_TRAPS_AND_LOCKING.md](CLEANUP_TRAPS_AND_LOCKING.md) § A file root will run never sits
  at a predictable `/tmp` name, and pre-flight the target so a failure explains itself: name the
  owner, and distinguish *"someone else owns it"* (remove as them or root) from *"you own it but the
  mode denies write"* (`chmod u+w`).

Ordering trap when the artifact is generated from the checkout it configures: emitting it **before**
the deploy that updates that checkout bakes in the *old* logic. Deploy first, then re-emit, then run.

## `set -euo pipefail`

Standard prologue on every ops script. One non-obvious interaction: commands
whose non-zero exit is *informative*, not an error (`diff`, `grep` with no
match), need explicit handling (`|| true`, or capture rc in an `if`) or the
script dies on a healthy host.

## Lockout discipline for login-path / SSH changes

Any change that can affect authentication or session setup (PAM, `sshd`
config, firewall rules touching :22):

1. Open and **hold** a second session on the target before `--apply`.
2. After the change, test a **fresh** connection (new TCP, no ControlMaster
   socket — see [SSH_FLEET_PATTERNS.md](SSH_FLEET_PATTERNS.md)). The held
   session reuses pre-change state and proves nothing about new logins.
   Neither does a "new" `ssh` from the same machine when `~/.ssh/config`
   multiplexes: it rides the held session's socket and never authenticates.
   Force it: `ssh -o ControlPath=none -o BatchMode=yes <host> true`.
3. Only after the fresh-connection check passes, close the held session.

## Grep portability hazard

Never build logic on quiet+invert grep (`! grep -qv …`, `grep -qvx …`).
Non-GNU greps — e.g. a box whose `/usr/bin/grep` is ugrep — handle the
quiet+invert combination order-dependently and unreliably. **Positive matches
(`-q`, `-qiE`, `-qx`, `-qF`) are portable**; invert in shell logic, not in
grep flags.

Second trap in the same area: grep's return code can't distinguish an active
config line from a commented one — a commented line still *contains* the
string. Parse line **shape**:

```bash
# ❌ DON'T: "is the module enabled?" via bare substring rc
grep -q 'pam_examplemod\.so' "$f" && state=enabled    # '#session … pam_examplemod.so' matches too

# ✅ DO: distinguish active vs commented vs absent by anchored line shape
if   grep -qE '^[[:space:]]*[^#[:space:]].*pam_examplemod\.so' "$f"; then state=active
elif grep -qE '^[[:space:]]*#.*pam_examplemod\.so'            "$f"; then state=commented
else                                                                      state=absent
fi
```

The three-way state matters: DRY-RUN reports it, `--apply`'s no-op fast path
keys off it, and `--revert` refuses to "un-comment" a line that was never
commented by this script.

## Locate by exact token; refuse on ambiguity

A script that finds the thing it will mutate by matching an **identifier** must match
a whole delimited token, not a substring. A word-boundary regex (`\bname\b`) is *not*
exact-token: punctuation is a word boundary, so `\bexample\.com\b` matches the
`example.com` inside `sub.example.com` — the locator silently targets a *subdomain's*
config when it meant the apex (or any superstring entry). Split on the field
delimiter and compare whole tokens:

```bash
# ❌ DON'T: substring/word-boundary — matches sub.example.com, api.example.com, …
grep -lE 'server_name[^;]*\bexample\.com\b' "$dir"/*

# ✅ DO: whole-token compare (awk splits the directive's value into fields;
#        strip the trailing ';' so the last name on the line still matches)
awk '/^[[:space:]]*server_name/ { for (i=2;i<=NF;i++) { t=$i; sub(/;$/,"",t); if (t=="example.com") f=1 } }
     END { exit(f?0:1) }' "$file"
```

And when the located target turns out to be **shared** — the file/block also serves
unrelated entries, so mutating or disabling it would take out bystanders — the script
must **refuse and exit non-zero with a clear message** ("X is shared with Y/Z; split
it or apply by hand"), not guess. A blind operator-side run is exactly where a
greedy match silently does the wrong thing; the fail-safe converts that into a stop.
(This is the locate-side twin of the precondition gate: when the script can't be sure
it's about to touch *only* the intended target, it doesn't proceed.)

## Detect the mechanism; don't hardcode one variant

The same capability ships under different unit/tool names across installs, and a check
that asserts **one** name false-FAILs (or false-PASSes) on the others. The canonical
case: a scheduled certificate renewer is `certbot.timer` on the distro package,
`snap.certbot.renew.timer` on the snap, and `/etc/cron.d/certbot` on older setups —
a `--verify` that only tests `systemctl is-active certbot.timer` reports "renewal not
scheduled" on a perfectly healthy snap host. Probe for **any** known variant:

```bash
renewal_scheduled() {            # echo which mechanism; return 0 if any is active
  systemctl is-active --quiet certbot.timer            && { echo certbot.timer; return 0; }
  systemctl is-active --quiet snap.certbot.renew.timer && { echo snap.certbot.renew.timer; return 0; }
  [ -f /etc/cron.d/certbot ]                           && { echo cron.d/certbot; return 0; }
  return 1
}
```

Same shape for "which firewall is active" (ufw / firewalld / nftables / raw iptables),
"which init owns this service", "apt vs dnf vs apk". The DRY-RUN should *report the
detected variant* so the operator sees which mechanism the host actually uses. For
firewalls this is a security question too: an empty listing in one backend can hide a rule in
another ([`../../deployment/references/CONFIG_STATES_INTENT.md`](../../deployment/references/CONFIG_STATES_INTENT.md)).

## A precondition must assert a PROPERTY — a forbidden NAME is the author's model

A guard, default or precondition gets written as the author's picture of the world — a
forbidden identifier, an expected constant, "the only instance is X" — instead of as the
property that actually decides whether the operation is correct or safe. Because the model
matches every case in view on the day it is written, the rule reads as principled and **no
test discriminates it from the right rule**. It stays invisible until a case outside the
model arrives, and then it fails in both directions at once: it **over-refuses, loudly and
at the worst moment** — blocking the first deployment whose topology legitimately differs —
while **under-covering, silently**: the hazard it was reasoned about is still reachable by
every route the model never enumerated.

The canonical shape is a string comparison against a value the author knows is wrong
*somewhere*:

```bash
# ❌ DON'T: encodes "the database is never the stack-local service" — true in ONE topology.
#           Blocks a deployment where that IS the correct value, and passes every failure
#           that matters: a typo'd hostname, a deleted DNS record, a container that was
#           never attached to the network.
[ "$DB_HOST" = "db" ] && die "DB_HOST must not be 'db' — point it at the database server"

# ✅ DO: probe the property, from the context that will actually use it
if ! docker exec "$APP" getent hosts "$DB_HOST" >/dev/null 2>&1; then
    if container_running "$APP"; then
        die "DB_HOST='$DB_HOST' does not resolve from inside $APP"
    fi
    warn "cannot check DB_HOST yet ($APP not running) — continuing"   # can't tell ≠ bad
fi
```

Three properties make the difference:

1. **Probe from the consuming context**, not from the script's own shell. "Does this name
   resolve from inside the process that will dial it" is the deciding property; "is this
   string equal to a value I distrust" is a picture of one deployment.
2. **Answer all three states** — *bad*, *good*, and *can't tell*. A probe whose own
   precondition is missing (the target isn't up yet) must warn and continue rather than
   block work it cannot judge. Boundary: this half rests on a single incident, and keeping a
   hard fail is legitimate once the guard reads the property directly and can therefore
   always answer. It is not a license to downgrade a guard that *can* answer.
3. **The failure message carries the model too.** Remediation advice attached to a
   name-based guard routinely names a component the newer deployment deliberately designed
   out, so the guard is not merely wrong — it actively steers the operator backwards.

Deliberate tension with the verify-side rule in
[`VERIFY_DISCIPLINE.md`](VERIFY_DISCIPLINE.md) § Remote black-box `--verify`, and it is not a
contradiction:
a `--verify` must assert the POSITIVE and fail CLOSED, because it certifies work that has
already happened; a precondition gates work that has *not* happened, so refusing on a
question it could not ask blocks a correct release for no evidence. Same script, opposite
default, decided by which side of the mutation the check sits on. (The permissive-failure
twin — a check that silently scores "could not run" as "passed" — is
[EVIDENCE_SCRIPTS_AND_FALSE_CLEANS.md](EVIDENCE_SCRIPTS_AND_FALSE_CLEANS.md); that is the
failure mode point 2 must not be used to introduce.)

Because a guard is only one expression of the belief, correcting the belief is a
corpus-wide sweep, not an edit: the same claim typically also sits in the script header, the
env example, the deploy guide and the README, and it survives longest in a *neighbouring*
repo's guide after the code is fixed — see `rules/RULE_self-sweep-before-push.md`.

## Verifying the effect

The craft of the `--verify` half — assert the positive code so an unreachable target fails
closed, break the TARGET not the input, error paths under the same contract, verify the exact
file you edited, a zero only counts when the method can produce a hit, prove a log line lands —
lives in [`VERIFY_DISCIPLINE.md`](VERIFY_DISCIPLINE.md).
