# Interactive `sudo -i` opens a login shell — `&&`-chained commands run in the WRONG session

**Fires when** authoring an operator command block / runbook / pasted instruction that "becomes
another user" with `sudo -iu <user>`, `sudo -i`, `su -`, or `su -l <user>`, then lists more commands.

The trap: `sudo -iu <user>` starts an **interactive login shell** for the target user and blocks
until that shell exits. So

```bash
sudo -iu svc && cd /srv/app && ./deploy.sh      # WRONG
sudo -iu svc; cd /srv/app; ./deploy.sh          # WRONG (same reason)
```

does **not** run `cd`/`./deploy.sh` as `svc`. The `&&` / `;` binds in the **caller's** shell; the
target's interactive shell opens, waits, and only after the operator exits it do the trailing
commands run — back as the *original* user, in the *original* CWD. In a pasted or stdin-fed
multi-line block it's worse: *which* shell consumes the trailing lines is environment-dependent
(bracketed-paste readline holds them for the caller's shell; a heredoc / raw tty queue feeds them to
the target's login shell) — the block executes nondeterministically, some steps under the wrong
identity either way.

This is the interactive sibling of scripted privilege drop (see
[`PRIVILEGE_DROP_PORTABILITY.md`](PRIVILEGE_DROP_PORTABILITY.md), which covers non-interactive
`setpriv` / `su -c` / `runuser` inside scripts). Here the point is *login-shell env*: you often
**want** `-i`/`-l` precisely because the target's environment (PATH, `XDG_RUNTIME_DIR`, `DOCKER_HOST`
for a rootless-docker service account, etc.) is set by its login profile — but that same login-shell
behavior is what breaks the chain.

## Two correct forms

**A — become the user, then run the commands *inside* that session** (runbook style: `sudo -i` on its
own line, commands on following lines, no `&&` across the boundary — and the operator types/pastes
the follow-up lines *after* landing in the target shell; pasting the whole block at once re-triggers
the trap):

```bash
sudo -iu svc
# now inside svc's login shell:
cd /srv/app
./deploy.sh
```

**B — one-shot: hand the whole sequence to the login shell.** `-l` makes `bash` a login shell so
*bash's* login files are sourced (`/etc/profile`, `~/.profile`-family — PATH / runtime-dir / rootless
env; a target whose passwd shell is zsh/fish keeps its own init out of this), and the commands run as
the target:

```bash
sudo -iu svc bash -lc 'cd /srv/app && ./deploy.sh'
```

`sudo -u svc -i -- <cmd> <args>` works too — sudo passes it to the target's login shell as a `-c`
string with each word escaped, so there's no hand-written quoting, but also no shell metacharacters:
it can't carry a `&&` chain. Prefer B for automation-ish blocks; prefer A when the operator needs to
eyeball intermediate output between steps.

**Form B's escaping leaves `$` alone, so write variables as `${var}`.** Before handing the command
to the login shell, sudo backslash-escapes every character except letters, digits, `_`, `-` and
`$`. The login shell therefore expands a plain `$var` before the inner `bash -lc` ever sees it.
A read-only loop on a sudo-rs box ran six times and every `docker inspect` got an empty argument:

```bash
sudo -iu svc bash -lc 'for n in $(docker ps -q); do docker inspect "$n"; done'    # ❌ $n expanded early, to nothing
sudo -iu svc bash -lc 'for n in $(docker ps -q); do docker inspect "${n}"; done'  # ✅ { is escaped, so ${n} arrives intact
```

`$(…)` survives, because the `(` is escaped. That is why a block that uses only command
substitution works and one with a loop variable does not. Test such a block through a stand-in for
the escaping, not through plain `bash -c`:

```bash
# stand-in for sudo -i's re-quoting: backslash every char but [A-Za-z0-9_$-], then a shell's -c
sudo_i_standin() {
    local out='' a c i
    for a in "$@"; do
        for ((i = 0; i < ${#a}; i++)); do
            c=${a:i:1}
            case $c in [A-Za-z0-9_\$-]) ;; *) out+='\' ;; esac
            out+=$c
        done
        out+=' '
    done
    sh -c "$out"
}
sudo_i_standin bash -c 'for n in a b; do echo "[$n]"; done'     # prints [] []
sudo_i_standin bash -c 'for n in a b; do echo "[${n}]"; done'   # prints [a] [b]
```

⚠ All `-i` forms run the target's *passwd* shell — for a `nologin` service account every form above
fails with "This account is currently not available"; use `su -s /bin/bash -l <user>` instead (see
[`PRIVILEGE_DROP_PORTABILITY.md`](PRIVILEGE_DROP_PORTABILITY.md)).

## Authoring the block: make success provable, name the box

Two rules that come from the same incident as
[`STRICT_MODE_HAZARDS.md`](STRICT_MODE_HAZARDS.md) § 15 (a guard that killed the session, so the
operator saw one `STOP` line above a fast prompt and read it as success):

- **End a state-changing block by printing what is now live** — image tag, revision, version string.
  Without it, a run that did nothing and a run that deployed look identical from the scroll-back, and
  "that was quick" is read as success. The last line is the acceptance criterion:
  `set +e; if ps=$(docker ps --format '{{.Names}}  {{.Image}}'); then printf '%s\n' "$ps" | awk -v s="$SERVICE" '$1==s {print; f=1} END {if (!f) {print "STOP: " s " is not running"; exit 1}}'; else echo "STOP: docker ps failed — live state UNKNOWN"; false; fi`
  — an exact name match, a missing service prints `STOP` instead of nothing, a failed probe
  says so rather than passing as "not running", and both `STOP` paths exit non-zero so nothing
  chained after the line can treat them as success. The leading `set +e` is what keeps that
  non-zero status from closing a session that still has `-e` on (see
  [`STRICT_MODE_HAZARDS.md`](STRICT_MODE_HAZARDS.md) § 15). POSIX syntax (bash, zsh, dash); a fish login shell
  needs it wrapped in `bash -c '…'`.
- **One block, one box.** A block that opens with workstation commands and continues with remote ones
  gets run wherever the operator's shell happens to be. Name the box in the heading, keep each block
  to that box, and end the block at a host boundary. A one-line guard makes the mistake announce
  itself: `test -r /path/that/exists/only/there || echo "STOP: wrong box"`. Leave `exit` out —
  at the top level of the operator's shell it closes their session. That guard only announces:
  the pasted lines after it still run. When they must not, put the guard and the block in one
  subshell, as [`STRICT_MODE_HAZARDS.md`](STRICT_MODE_HAZARDS.md) § 15 does.

## Rule of thumb

Never `&&`/`;`-chain after an interactive `sudo -i` / `su -`. Either put the become-user command on
its own line (and everything after it is understood to run *inside* that session), or wrap the whole
command list in `sudo -iu <user> bash -lc '…'`. When writing the block, mentally mark the `sudo -i`
line as a session boundary — nothing after it on the *same* logical line belongs to the target user.
