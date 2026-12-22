# Moving a service to a new host or image: what does not come along

**Fires when** an app moves to another box, from a host install into a container image, or onto a
new base image. It also fires when a new container takes over work an old one did (a split-out
scheduler, a cron container).

A move copies what someone listed: the code, the env file, the database. The failures below
came from what nobody listed, because the old host provided it without anyone writing it down.
None of them failed at deploy time. Each failed later, on the one request or the one night that
needed the missing piece, and each was found by someone, not by a check.

## 1. The outbound IP changes, and every allow-list refuses the new one

An app moved to a new box. From that minute, every call it made to a partner's XML API was
refused with `401`: availability pushes, reservation pulls, rate reads. The token was fine and was
refreshed every two minutes. The partner accepts calls only from addresses on a per-property
allow-list, and the new box's address was not on it. It went on for 43 hours, for three reasons:

- the cron endpoints that wrap those calls answered `200` throughout (see
  [`../../shell/references/VERIFY_DISCIPLINE.md`](../../shell/references/VERIFY_DISCIPLINE.md)
  § A 200 is not "ready");
- the admin screen that reads the partner's rooms showed an empty list on a `401`, with no error;
- the rehearsals ran on test copies with the integration switched off, so no real partner call
  had ever left the new box.

Two weeks later the same estate's next moves were gated on it. Several clients' own firewalls
allow-list the app's address for their on-site systems, and each one had to add the new address
before its move.

- **Before the switch, list every outside party that allow-lists the old address**: partner
  APIs, clients' firewalls and databases, your own services that accept calls by source address.
  Get the new address added, and keep the old one until the move is finished.
- **Check from the new box, per party, against the party's real answer.** A TCP connect is not
  that answer, and neither is a wrapper's `200`. For a database behind a client's firewall, getting
  as far as the login prompt (a pre-login reply, a listener accepting the connection) proves the
  firewall is open.
- **After the switch, count the outside calls and their faults per hour** for the first hour.
- **A rehearsal with an integration switched off proves nothing about that integration.** Say so
  next to the rehearsal's verdict
  ([`../../shell/references/GREEN_RUN_UNIVERSE_TOO_SMALL.md`](../../shell/references/GREEN_RUN_UNIVERSE_TOO_SMALL.md)
  § Write the bound beside the verdict).

## 2. Log retention names directories, not writers

On one host the log cleanup was a nightly delete plus a logrotate file, both naming the app's log
directory. Then the tenants' cron jobs moved into their own container, which ran the same code with
its own `log/` bind mount. Every log those jobs wrote went to a directory no cleanup knew about.
The disk lost about 6.5 GB a day and held 88 GB of such logs when a census found them. The same
thing had happened twice before on the same estate: when the app first moved into a container
(about 10 GB a day), and when another tenant group moved to a new box (about 10 GB a day). The log
shipper had no input for the new directory either, so those logs never reached the log store.

- **When a container that writes logs is added or gets a new log mount, add its directory to log
  rotation and to the log shipper in the same change.**
- **Watch the nightly cleanup's free-space jump for a week afterwards.** A jump that shrinks while
  the disk keeps falling means a writer has moved out of the cleanup's reach.
- **Choose the rotation style by how the writer holds its file.** A writer that opens the file for
  each line can be rotated by renaming. A writer that keeps the file open needs `copytruncate`
  (measured on one app: about one second of lines lost to the shipper per rotation, against the
  rest of any in-flight request with rename and recreate).
- **The rotating user must be able to read the file.** One logger created its files with PHP's
  `chmod($f, 666)`: decimal 666, which is `01232` in octal (sticky bit, owner write-only). The
  owner could not read its own logs, so logrotate could not copy them. Write file modes in octal
  (`0666`), and give existing files a readable mode before the first rotation.

## 3. An image built to mirror a host carries only what its check compares

An app moved from a host into an image. The image was checked against the host's list of PHP
modules, and CI failed on any missing or extra module. `imagick` was on the list and loaded. What
Imagick needs outside PHP was on no list: a program it runs to read PDFs (Ghostscript), and a
policy file under `/etc` that someone had edited on the host to allow the PDF coder. Neither fails
at build time or at start-up. Every "render this coupon as an image" request failed with a 500 for
33 days, and nobody reported it. The PDF version of the same coupon worked throughout.

When an app moves from a host into an image, or onto a new base image, list three things besides
the language modules:

- **programs the app or its libraries run**: delegates such as `gs` behind ImageMagick, and
  anything called through `exec`, `proc_open` or a library's delegate table;
- **files under `/etc` that differ from their package's default on the old host** (`debsums -ce`
  lists them on Debian and Ubuntu);
- **one request per feature that uses them**, run against the new image before the switch. A
  module that loads only proves that the module loads.

Put the proof in the build: the fixed image converts a real one-page PDF to PNG as the app's user,
or the build fails. A package list can lose an entry at the next clean-up. A failing build cannot
be overlooked.

**Opening a coder widens what uploads can reach.** ImageMagick picks the decoder from a file's
content, not its name. Once the PDF coder is readable, a PDF uploaded as `photo.jpg` reaches
Ghostscript through any call that opens an uploaded file. Open uploads with the format named
(`jpeg:<path>`, or a coder allow-list in the policy), and keep PS, EPS and XPS denied.

The same family: one image's health check asked php-fpm for a pong, but one container started
from that image ran only the cron scheduler, so the check failed on a healthy container. Write
the health check for the process the container really runs.

## 4. Config that pointed at the old host's loopback

Env files copied to a new box still pointed a database at `127.0.0.1`, or set `APP_URL` to
`localhost`. On the old host something listened there. On the new one nothing does, or something
else does. Before the switch, grep the moved env files for `127.0.0.1`, `localhost` and `::1`,
and resolve each one to what really serves it on the new box.

## 5. Probes and alerts that still point at the old host

DNS followed a moved service, but the monitoring config was not switched with it. The probes
went on watching the old address: one alert fired for a name that now resolved elsewhere, and a
blocklist check kept firing for a name that no longer resolved. A probe that watches the old host
either raises false alerts or silently watches nothing. Move the monitoring targets in the same
change as the service, and retire the old ones.

Related: [`CONFIG_STATES_INTENT.md`](CONFIG_STATES_INTENT.md) (a live change is lost at the next
redeploy) · [`ROOTLESS_DOCKER.md`](ROOTLESS_DOCKER.md) (published ports hide the client's source
address; restart policies after a daemon restart) ·
[`STATEFUL_DATA_BIND_MOUNTS.md`](STATEFUL_DATA_BIND_MOUNTS.md) (moving the data itself) ·
[`ALERT_SILENT_DECAY.md`](ALERT_SILENT_DECAY.md).
