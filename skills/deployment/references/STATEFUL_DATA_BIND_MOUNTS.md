# Stateful data lives in host bind mounts, not named volumes

A production database, and any data that cannot be rebuilt (uploads, user files), lives in a **host
bind-mount directory**: a fixed path outside the git checkout, owned for the container's uid. Never
in a Docker named volume. Caches and rebuildable state (redis cache, build caches, an ACME store you
can re-issue) may stay named volumes.

## The incident that set the rule

A cutover script moved a production stack to a new compose project. It copied the MySQL named volume
into a new named volume, and it also copied the old volume's `com.docker.compose.config-hash` label.
Compose v5.7 then saw a config mismatch on that volume and asked "Recreate (data will be lost)?".

- Under `up -d -y`, or after a `y` typed at an ordinary terminal deploy (`up -d --force-recreate --wait`),
  it recreated the volume **empty**.
- Without a tty it kept the data, so the script's own test passed. An independent review reproduced the
  data loss on real compose.

A bind mount has no compose-owned label, so there is nothing for compose to recreate.

## Three named-volume failure modes

1. **Label drift** (the incident): compose owns the volume's config-hash label and may offer to recreate
   it; `-y` or a typed `y` makes that an empty database. The behaviour depends on whether a tty exists,
   so a script test can pass while a human deploy loses data.
2. **`docker compose down -v` deletes named volumes.** One flag in a teardown or cleanup habit removes the
   database. A bind directory survives it.
3. **Volumes are keyed by project name** (`<project>_<key>`). Renaming or moving a project starts an empty
   database unless the volume is copied or marked `external`.

## How

Keep the tracked compose file generic with a variable source:

```yaml
services:
  db:
    volumes:
      - ${APP_MYSQL_DATA:-mysql-data}:/var/lib/mysql
volumes:
  mysql-data:
```

A path value in `APP_MYSQL_DATA` (e.g. `/srv/app/mysql`) gives a bind mount; unset keeps the named volume
for other installs. Compose treats a source starting with `/` or `.` as a bind and anything else as a
volume name, so use an absolute path and never a bare name for the bind.

Moving existing data:

1. Create the directory as root, owned by the image's uid/gid. Read them from the image
   (`docker run --rm --entrypoint id <image> mysql`), never guess.
2. Stop the database cleanly first, with enough stop grace (`stop_grace_period`, or `docker stop -t 120`) for a
   clean shutdown. Copying files from a running or killed database gives a copy that needs crash recovery.
3. Copy preserving ownership and modes (`cp -a` or `rsync -a`), from the old volume's mountpoint.
4. Prove the copy before the old volume is touched: file manifest (names, sizes) matches; row counts per
   table match; `CHECKSUM TABLE` matches on the tables that matter.
5. Keep the old volume until a soak period passes; remove it with a recorded backup.

## Verify from the running system

- `docker inspect <db>` Mounts shows `Type=bind` and `Source=<the path>`.
- The files survive `docker compose down -v`: test it on a copy or a staging stack, then bring it back up
  and count rows.
- `docker compose up -d` (and `--force-recreate`) reports no volume recreate and no prompt.

A config line proves intent only; see [CONFIG_STATES_INTENT.md](CONFIG_STATES_INTENT.md).

## When NOT to

- Ephemeral CI or test stacks: a named volume that `down -v` cleans up is what you want.
- A managed database: there is no local data directory.

## Neighbours

- [CONTAINER_SINGLE_FILE_MOUNT.md](CONTAINER_SINGLE_FILE_MOUNT.md): single-file binds and volumes shadowing image content.
- [CICD.md](CICD.md): reusing a literal-named volume for rebuildable state such as an ACME store. That is the
  cache case; a database is not.
