# CI/CD Integration

Companion reference to [`../SKILL.md`](../SKILL.md). Covers automated deployment pipelines (GitHub Actions, GitLab CI) that wrap the `deploy.sh` toolchain, plus change-detection, secrets, approval gates, and notifications.

**Principle:** CI **wraps** `deploy.sh`; it does not reimplement the logic. The same script runs locally, remotely, and from CI — one code path, one set of bugs.

## GitHub Actions

`.github/workflows/deploy.yml`:

```yaml
name: Deploy

on:
  push:
    branches: [deployment]
  workflow_dispatch:
    inputs:
      environment:
        description: 'Target environment'
        required: true
        default: 'staging'
        type: choice
        options: [staging, production]

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: ${{ inputs.environment || 'staging' }}
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0          # full history for change detection

      - name: Setup SSH
        uses: webfactory/ssh-agent@v0.9.0
        with:
          ssh-private-key: ${{ secrets.SSH_PRIVATE_KEY }}

      - name: Pin host key
        run: |
          mkdir -p ~/.ssh
          ssh-keyscan -H ${{ secrets.DEPLOY_HOST }} >> ~/.ssh/known_hosts

      - name: Deploy
        run: |
          ssh ${{ secrets.DEPLOY_USER }}@${{ secrets.DEPLOY_HOST }} \
            "cd ${{ secrets.DEPLOY_DIR }} && \
             DEPLOY_NON_INTERACTIVE=1 ./tools/deploy.sh"
```

**Host-key verification is non-negotiable.** Never use `-o StrictHostKeyChecking=no`: a MITM (or a compromised network at the runner) can silently substitute a controlled host for the deploy target, exfiltrate the deploy key, or inject malicious commands. `ssh-keyscan -H <host>` on first setup, or — better — pin the expected fingerprint in a secret and verify it before the scan.

## GitLab CI

`.gitlab-ci.yml`:

```yaml
stages: [test, deploy]

.deploy_template: &deploy
  stage: deploy
  before_script:
    - mkdir -p ~/.ssh && chmod 700 ~/.ssh
    - echo "$SSH_PRIVATE_KEY"  > ~/.ssh/id_rsa     && chmod 600 ~/.ssh/id_rsa
    - echo "$SSH_KNOWN_HOSTS" > ~/.ssh/known_hosts && chmod 644 ~/.ssh/known_hosts
  script:
    - ssh $USER@$HOST "cd $DIR && DEPLOY_NON_INTERACTIVE=1 ./tools/deploy.sh"

deploy_staging:
  <<: *deploy
  variables: { USER: $STAGING_USER, HOST: $STAGING_HOST, DIR: $STAGING_DIR }
  environment: { name: staging, url: https://staging.example.com }
  only: [develop]

deploy_production:
  <<: *deploy
  variables: { USER: $PRODUCTION_USER, HOST: $PRODUCTION_HOST, DIR: $PRODUCTION_DIR }
  environment: { name: production, url: https://example.com }
  when: manual
  only: [main]
```

## Automated change detection

Pre-deploy, decide whether a DB backup is required:

```yaml
- name: Detect migrations
  id: migrations
  run: |
    if git diff --name-only \
         ${{ github.event.before }} ${{ github.sha }} | grep -q "migrations/"; then
      echo "has_migrations=true" >> $GITHUB_OUTPUT
    fi

- name: Backup database (if migrations detected)
  if: steps.migrations.outputs.has_migrations == 'true'
  run: |
    ssh $DEPLOY_USER@$DEPLOY_HOST \
      "cd $DEPLOY_DIR && ./scripts/backup_db.sh"
```

The local `deploy.sh` performs the same detection; CI just hoists the backup step ahead of the deploy so a failed backup blocks the run.

## Path filters for image-building workflows

A workflow that builds a container image and runs an e2e suite costs minutes per run (≈3 warm /
≈9 cold on a 2-vCPU runner); a three-file docs PR triggered the full run once. Filter at the
**trigger**, not with a step-level `if` — a false step-level condition skips the step, but the job
has already started and spends a runner:

```yaml
on:
  pull_request:
    types: [opened, synchronize, reopened, ready_for_review]
    paths-ignore: ['docs/**', '**/*.md', 'VERSION', 'LICENSE', '.gitignore']
  push:
    branches: [main]          # your trunk branch
    paths-ignore: ['docs/**', '**/*.md', 'VERSION', 'LICENSE', '.gitignore']   # same list
```

Two checks before adding it: (1) **nothing on the ignore list is a build input** — grep the
Dockerfile, bundler config and deploy scripts for each path (a version file that is only echoed
by a deploy log line is safe; one baked into the artifact is not); (2) **the check is not a
required status check** on the protected branch — with `paths-ignore` the run never starts, and a
required check that never reports blocks every docs-only merge
(`gh api repos/<owner>/<repo>/rules/branches/<branch>`). Keep the workflow file itself *out* of
the ignore list so the change that adds the filter still runs the gate once as proof. A docs-only
merge commit on the trunk has the same image inputs as its already-gated parent, so the `push`
filter is safe for a "gate every trunk SHA" policy.

## Secrets

Minimum set for SSH-based deployment:

| Secret                                       | Purpose                                                |
| -------------------------------------------- | ------------------------------------------------------ |
| `SSH_PRIVATE_KEY`                            | Deploy-user private key (ed25519 recommended)          |
| `SSH_KNOWN_HOSTS`                            | Pinned server fingerprints (GitLab) — pre-scanned once |
| `DEPLOY_USER` / `DEPLOY_HOST` / `DEPLOY_DIR` | Target                                                 |
| `CERTBOT_EMAIL`                              | Let's Encrypt registration                             |
| `DOMAIN`                                     | Certificate subject                                    |
| `SLACK_WEBHOOK_URL`                          | Optional, for deploy notifications                     |

**Rotation:**

- Rotate the deploy key on every staff change.
- Use a dedicated deploy-only account on the server — not a developer account, not `root`.
- Consider restricting the shell to `rrsync` or a wrapper that only accepts `./tools/deploy.sh`, to bound blast radius if the key leaks.

## Approval gates

### GitHub Actions — manual approval for production

```yaml
jobs:
  deploy_production:
    environment:
      name: production      # Configure "required reviewers" in GitHub → Settings → Environments
      url: https://example.com
    # ... steps
```

### GitLab CI — manual trigger

```yaml
deploy_production:
  when: manual
  only: { refs: [main] }
```

### Branch protection

`deployment` (or `production`) branch must require:

- PR review
- Up-to-date with `main`
- Status checks passing
- **No force-push** (the rollback-via-force-push pattern is a human, local-branch operation; CI should never push-force to protected branches)

## Notifications

Slack on deploy result:

```yaml
- uses: 8398a7/action-slack@v3
  if: always()
  with:
    status: ${{ job.status }}
    text: "Deploy to ${{ inputs.environment }} ${{ job.status }}"
  env:
    SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK_URL }}
```

## Security checklist

- [ ] Dedicated deploy key (not a developer SSH key)
- [ ] Host fingerprints pinned via `known_hosts` — never `StrictHostKeyChecking=no`
- [ ] Staging and production secrets separated at the environment level
- [ ] Required reviews on `deployment` branch merges
- [ ] Deploy logs retained ≥90 days (CI provides this by default)
- [ ] Rollback is **not** auto-triggered on pipeline failure — human-in-the-loop only (DB rollback is destructive; code rollback may require branch-protection bypass)
- [ ] Secret rotation schedule (quarterly minimum, or on any staff change)

## Anti-patterns

- ❌ Reimplementing deploy logic inside the pipeline — drift from `deploy.sh` guarantees CI behavior diverges from local behavior.
- ❌ Auto-deploy on `main` push — production deploys should always be deliberate.
- ❌ Embedding the deploy key in the repo (even encrypted) — use the CI secret store.
- ❌ Silent rollback on failure — leaves the human unaware the state changed.
- ❌ `chmod 777` anywhere in the pipeline — if permissions are wrong, fix the cause.
- ❌ **A copy-paste runbook that spans privilege contexts** (dev → root → scoped-sudo). Each context switch is a place to get root/quoting/ordering wrong; a human hand-copying 20 commands across three shells foot-guns repeatedly. Prefer one **idempotent, self-testing setup script** (below).
- ❌ **Destructive cleanup (`shred`/`rm`) inline with the step that produced the artifact**, before the end-to-end result is verified. If a later step fails, the shredded key/temp/backup is exactly what the retry needs. Gate all destruction on a green verification; put it in a "housekeeping — only once green" step at the end.

## Prefer an idempotent setup script over a multi-context runbook

For first-time provisioning that touches several privilege contexts, ship a single **idempotent,
re-runnable** script instead of a runlist:

- **Self-test the credential before relying on it.** e.g. mint a token and assert it succeeds
  *before* the `git clone` that depends on it — a half-failed setup then aborts with a clear cause
  instead of an opaque downstream error.
- **Handle re-runs.** `install -d` is idempotent; a partial checkout dir needs `rm -rf` before a
  fresh `git clone` (clone refuses a non-empty target); reused → `fetch && checkout && pull --ff-only`.
- **No destructive steps inside it.** Setup places and verifies; a *separate* post-verify step cleans
  up. (See the destructive-cleanup anti-pattern above.)
- **Transfer safely.** When a host has no easy way to receive a script file, a `base64 -d > f <<'B64'`
  one-liner (verify the sha256 after decode) beats pasting raw multi-heredoc scripts that a terminal
  can mangle.

## Cutover onto a durable git-pull checkout (from `/tmp`, rsync, or a rehearsal placement)

Moving a *live* service onto a durable git-pulled checkout without an outage or a re-issued cert:

1. **Reconcile the RUNNING stack's compose project name first.**
   `docker inspect -f '{{index .Config.Labels "com.docker.compose.project"}}' <container>`. If the
   new `up -d --project-name X` uses a **different** project name than the live stack, compose starts
   a **parallel** stack that collides on the published ports (`:80/:443`) and fails — it is *not* an
   in-place recreate. Match the project name (→ in-place recreate) or plan an explicit stop-old →
   start-new with stated brief downtime.
2. **Reuse the literal-named state volume so stateful data isn't regenerated.** (Rebuildable state only, such as the ACME store; a database or uploads go in a host bind mount, see [STATEFUL_DATA_BIND_MOUNTS.md](STATEFUL_DATA_BIND_MOUNTS.md).) A named volume
   pinned by literal `name:` (not the compose-project-prefixed default) lets the new stack reuse the
   old one — e.g. an ACME `acme.json` volume so the **prod TLS cert is reused, not re-issued** (which
   would burn CA rate limits and briefly serve a fresh/untrusted cert). Confirm the live volume's
   literal name (`docker volume ls`) *before* the first `up -d`.
3. **Verify green BEFORE any teardown**, then decommission the old placement. (Cert issuer is
   production + unchanged `notBefore` = reused; routing checks pass — script these as a
   repeatable verify step.)

## `gh pr edit --title/--body` can abort on Projects-classic — patch via the REST API

On repos that still have **Projects (classic)** enabled, `gh pr edit --title …` / `--body …` fails the
**whole mutation** — it fetches `repository.pullRequest.projectCards` over GraphQL, which errors with a
Projects-classic deprecation notice, and `gh` exits non-zero **without applying the title/body change**
(silently: the command prints the notice, looks like a warning, but nothing changed). Any automation
that retitles/re-bodies a PR (a review loop, a `/wrap`/`/compound` step) silently no-ops.

**Fix — use the REST endpoint, which doesn't touch Projects:**
```bash
gh api "repos/$OWNER/$REPO/pulls/$N" -X PATCH -f title="…"           # title
gh api "repos/$OWNER/$REPO/pulls/$N" -X PATCH -F body=@body.md       # body from a file (multi-line safe)
```
`gh pr ready` / `gh pr create` are unaffected (no projectCards fetch); it's specifically the
`edit`-existing-PR path. Verify the change actually landed (`gh pr view $N --json title,body`) rather
than trusting the exit line.
