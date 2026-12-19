# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

_(no unreleased changes yet)_

## [1.10.38] - 2026-12-19

### Security

- **`wordpress:7.2.0` was rebuilt upstream**; the pin moved from `sha256:572ef519ee46…` to `sha256:8d801e7fb2d0…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.10.37] - 2026-12-18

### Changed

- **`wordpress:7.1.5` moved to `wordpress:7.2.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:941d9c397e4e…` to `sha256:a1e9a176df27…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.10.36] - 2026-12-16

### Security

- **`mariadb:11.4` was rebuilt upstream**; the pin moved from `sha256:221c31c85c22…` to `sha256:a106fece95d9…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:dfa0119fead6…` to `sha256:941d9c397e4e…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.10.35] - 2026-12-11

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:e7db1d52872c…` to `sha256:dfa0119fead6…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.10.34] - 2026-12-09

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:00c9734983e7…` to `sha256:e7db1d52872c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Fixed

- **ShellCheck 0.12.0 no longer fails this template's CI.** The test scripts had `grep -q` at the end of a pipe under `pipefail`. `grep -q` quits at the first match, the producer can then die of SIGPIPE, and the pipeline's exit code becomes a race: a check could fail or pass by timing. They now read the whole stream (`grep PATTERN >/dev/null`), which keeps the same meaning without the race (ShellCheck SC2337). The lint job runs ShellCheck 0.12.0 pinned by digest instead of `:stable`, so a new ShellCheck arrives as a refresh on a branch and not as a red main.

## [1.10.33] - 2026-12-03

### Security

- **`mariadb:11.4` was rebuilt upstream**; the pin moved from `sha256:3142de550b6c…` to `sha256:221c31c85c22…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Changed

- **Traefik 3.7 moved to 3.8.** Traefik 3.7 left support on 2026-11-23; 3.8.0 is the supported line. The pin moved from `3.7` to `3.8@sha256:00c9734983e7…` (the multi-arch index digest, checked against Docker Hub). Nothing in this template's Traefik configuration is on the 3.8 migration list: the changes are to the Kubernetes Gateway API and Ingress-NGINX providers, wildcard ACME hosts, BasicAuth passwords over 1024 bytes and path-sanitising edge cases. Deployment Verification runs the stack on it.

## [1.10.32] - 2026-11-29

### Security

- **`mariadb:11.4` was rebuilt upstream**; the pin moved from `sha256:a8992b5e5404…` to `sha256:3142de550b6c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.10.31] - 2026-11-25

### Security

- **`wordpress:7.1.5` was rebuilt upstream**; the pin moved from `sha256:637eaaa925da…` to `sha256:9b46af6a41fd…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.10.30] - 2026-11-24

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:b7b1b31e6440…` to `sha256:649c6476d4c4…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.10.29] - 2026-11-21

### Security

- **`mariadb:11.4` was rebuilt upstream**; the pin moved from `sha256:5e73baf8179b…` to `sha256:a8992b5e5404…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.10.28] - 2026-11-20

### Security

- **`wordpress:7.1.5` was rebuilt upstream**; the pin moved from `sha256:5ae5182618e8…` to `sha256:637eaaa925da…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.10.27] - 2026-11-19

### Changed

- **`wordpress:7.1.4` moved to `wordpress:7.1.5`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.10.26] - 2026-11-14

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:c1ea95f3b3ea…` to `sha256:b7b1b31e6440…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.10.25] - 2026-11-13

### Security

- **`mariadb:11.4` was rebuilt upstream**; the pin moved from `sha256:d1891ede5a55…` to `sha256:5e73baf8179b…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.10.24] - 2026-11-13

### Security

- **`wordpress:7.1.4` was rebuilt upstream**; the pin moved from `sha256:6888208af0e3…` to `sha256:ff7acd964e36…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.10.23] - 2026-11-12

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:f4bb143d1135…` to `sha256:c1ea95f3b3ea…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Fixed

- **An index pushed again over the same build is no longer reported as drift.** The daily pin check compared each pin with the digest the tag's index has now and failed on any difference, so a publisher re-pushing the index over the very same images (a platform added, an attestation rewritten) turned it red for an image nobody rebuilt, and no pin would ever move to turn it green. It now also compares the linux/amd64 build under both digests, the one CI runs and proves: the same build passes with a notice naming both digests, a new build fails as drift exactly as before, and a build that cannot be read still fails.

## [1.10.22] - 2026-11-08

### Security

- **The database password is no longer on any command line.** The backup loop ran `mariadb-dump -p"…"`, and `wordpress-restore-database.sh` handed the password to `docker exec -e MYSQL_PWD=…`. Both put the value in a process's arguments, and every user on the host reads those with `ps`: `/proc/<pid>/cmdline` is world-readable, and the host sees every container's processes. The client overwrites its copy once it has parsed it, but only after it was readable, and the overwrite leaves the password's length on show as a row of `x`. Now the client reads `MYSQL_PWD` from its environment, set inside the container, and the password never leaves the backups container. Verified on the pinned `mariadb:11.4`: it reads the variable (a wrong value is refused with 1045) and prints no warning. CI proves it on every run: one backup is held open by a table lock while every command line on the runner and in the backups container is read, and a sampler reads every command line on the runner for the whole suite. Neither may contain the password, compared through a file so the value is never printed.

## [1.10.21] - 2026-11-06

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:92627e6a99f7…` to `sha256:f4bb143d1135…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.10.20] - 2026-11-06

### Security

- **`wordpress:7.1.4` was rebuilt upstream**; the pin moved from `sha256:04b6c5d0dd2c…` to `sha256:6888208af0e3…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:68ae5fe5b64c…` to `sha256:92627e6a99f7…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.10.19] - 2026-11-06

### Security

- **`wordpress:7.1.4` was rebuilt upstream**; the pin moved from `sha256:1f59452d2cee…` to `sha256:04b6c5d0dd2c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.10.18] - 2026-11-04

### Security

- **`wordpress:7.1.4` was rebuilt upstream**; the pin moved from `sha256:12ec50e21cb8…` to `sha256:1f59452d2cee…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:e9338a01a433…` to `sha256:68ae5fe5b64c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.10.17] - 2026-10-31

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:1336e85aaed2…` to `sha256:e9338a01a433…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.10.16] - 2026-10-29

### Security

- **`wordpress:7.1.4` was rebuilt upstream**; the pin moved from `sha256:c29618a5392c…` to `sha256:12ec50e21cb8…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.10.15] - 2026-10-29

### Changed

- **`wordpress:7.1.3` moved to `wordpress:7.1.4`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.10.14] - 2026-10-28

### Security

- **`wordpress:7.1.3` was rebuilt upstream**; the pin moved from `sha256:e5a724ec7ad9…` to `sha256:8901759bfbb7…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.10.13] - 2026-10-27

### Security

- **`mariadb:11.4` was rebuilt upstream**; the pin moved from `sha256:250e1609e93c…` to `sha256:d1891ede5a55…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`wordpress:7.1.3` was rebuilt upstream**; the pin moved from `sha256:d42f63cb89ad…` to `sha256:e5a724ec7ad9…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:c8a121e4bb13…` to `sha256:1336e85aaed2…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.10.12] - 2026-10-23

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:22a759fb803a…` to `sha256:c8a121e4bb13…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.10.11] - 2026-10-22

### Security

- **`wordpress:7.1.3` was rebuilt upstream**; the pin moved from `sha256:f3e6835fa7d4…` to `sha256:d42f63cb89ad…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:6d3e069ee484…` to `sha256:22a759fb803a…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.10.10] - 2026-10-22

### Security

- **`wordpress:7.1.3` was rebuilt upstream**; the pin moved from `sha256:e4447d68aa14…` to `sha256:f3e6835fa7d4…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.10.9] - 2026-10-21

### Security

- **`wordpress:7.1.3` was rebuilt upstream**; the pin moved from `sha256:81a34254acaa…` to `sha256:e4447d68aa14…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:0f6150202bc1…` to `sha256:6d3e069ee484…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.10.8] - 2026-10-17

### Security

- **`mariadb:11.4` was rebuilt upstream**; the pin moved from `sha256:1292844148b3…` to `sha256:250e1609e93c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.10.7] - 2026-10-16

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:575fa15b1350…` to `sha256:0f6150202bc1…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.10.6] - 2026-10-14

### Security

- **`wordpress:7.1.3` was rebuilt upstream**; the pin moved from `sha256:8ecd8d8e3741…` to `sha256:81a34254acaa…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Added

- **CI fails on an anonymous volume.** A `VOLUME` an image declares and no mount covers becomes an anonymous volume: never backed up, and replaced by an empty one on `down`/`up`. The deployment verification now inspects every container it starts and fails on one, unless `.github/anonymous-volumes` lists it with the reason. GLPI's data lived in exactly such a volume from 2026-08-31 to 2026-10-11.

## [1.10.5] - 2026-10-08

### Changed

- **`wordpress:7.1.2` moved to `wordpress:7.1.3`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:b588cb566045…` to `sha256:575fa15b1350…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.10.4] - 2026-10-07

### Security

- **`wordpress:7.1.2` was rebuilt upstream**; the pin moved from `sha256:736761c95c32…` to `sha256:e04cf657f248…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:24841fe2de73…` to `sha256:b588cb566045…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.10.3] - 2026-10-06

### Security

- **`wordpress:7.1.2` was rebuilt upstream**; the pin moved from `sha256:4abf7a450ee4…` to `sha256:736761c95c32…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Fixed

- **`update.sh` no longer stops without a word when a release adds a variable and no compose file requires one.** The search for `${VAR:?}` came back empty, and under `pipefail` that empty result ended the script with status 1 right after it listed the new variables.
- **`update.sh` stops on a `.env` it cannot read, before the checkout.** It used to fall through: every new required variable read as "not set", or, with none, the tree moved to the new tag and `docker compose up` failed on the permission. Now it names the file, its owner and mode, and changes nothing.

## [1.10.2] - 2026-10-02

### Security

- **`mariadb:11.4` was rebuilt upstream**; the pin moved from `sha256:70cc072b29b4…` to `sha256:1292844148b3…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.10.1] - 2026-09-30

### Security

- **`wordpress:7.1.2` was rebuilt upstream**; the pin moved from `sha256:8ae73d594a15…` to `sha256:4abf7a450ee4…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.10.0] - 2026-09-26

### Added

- **Traefik's timeouts on the HTTPS entry point can be set from `.env`.**
  `TRAEFIK_READ_TIMEOUT`, `TRAEFIK_WRITE_TIMEOUT` and `TRAEFIK_IDLE_TIMEOUT`
  default to Traefik's own values (60s, 0s, 180s), so nothing changes unless
  you set them. Traefik reads its static configuration from one source, here
  the command in the compose file, and an override file can only replace that
  command whole; a variable is the way to tune it and keep taking updates.
  The same change was asked for in the [Keycloak template](https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose), and every template in the fleet gets it at once.

## [1.9.2] - 2026-09-26

### Security

- **`wordpress:7.1.2` was rebuilt upstream**; the pin moved from `sha256:bb209c8ab111…` to `sha256:8ae73d594a15…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.1] - 2026-09-23

### Fixed

- **The application data restore could not run on this stack.** It was written
  for the Bitnami image and refused any path but `/bitnami/wordpress/`, while
  this stack runs the official image with its data at `/var/www/html`. The
  database restore kept its own copy of the backup directory and called
  wp-cli, which the official image does not ship.
  Both scripts now take every path, name and credential from the running
  backups container, accept the backup file name as an argument, stop the
  application while they work and start it again whatever happens, and CI
  runs them: a marker written after a backup must be gone once that backup
  is restored, for the database and for the application data. The tests
  used to restore with their own copy of the commands, which is how the
  shipped scripts could drift while every run was green.

### Changed

- **The freshness check has its own workflow, Pin Freshness.** It ran inside Deployment Verification, whose badge is the one at the top of this README. Across the fleet, nine red runs in ten were a pin one version behind - which the fleet's triage moves within the day - and a reader cannot tell that from a stack that does not boot. The badge now says whether the stack boots. The job itself is unchanged.
- **`wordpress:7.1.1` moved to `wordpress:7.1.2`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.9.0] - 2026-09-22

### Fixed

- **The www redirect never existed for anyone who deployed from `.env.example`.**
  `WORDPRESS_ROOT_DOMAIN` was referenced by the `redirect-to-www` router and was
  not in `.env.example`, so the rule rendered as ``Host(``)``. Traefik parses
  that, builds the load balancer and the middleware chain, and then drops the
  router at the last step with one line at debug level:
  `error while checking rule Host: empty args for matcher Host, []`. Nothing
  fails, no container is unhealthy, and `https://example.com` simply does not
  redirect to `www`.

### Changed

- **`WORDPRESS_ROOT_DOMAIN` is now required** and carried in `.env.example`. An
  empty value stops `docker compose up` naming the variable, instead of
  producing a router that is silently discarded.

  **Action required for existing deployments:** add `WORDPRESS_ROOT_DOMAIN` to
  your `.env` — your site's hostname without the `www.`. `./update.sh` refuses
  to move and names the variable before anything changes, so an update cannot
  strand a running stack.

## [1.8.6] - 2026-09-21

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:1c32e7c36820…` to `sha256:24841fe2de73…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.5] - 2026-09-19

### Changed

- **`wordpress:7.1.0` moved to `wordpress:7.1.1`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.8.4] - 2026-09-18

### Security

- **`mariadb:11.4` was rebuilt upstream**; the pin moved from `sha256:65ad406b90f2…` to `sha256:70cc072b29b4…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`wordpress:7.1.0` was rebuilt upstream**; the pin moved from `sha256:74103f21d460…` to `sha256:edeeae67330a…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:f86a2cab1b5c…` to `sha256:1c32e7c36820…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.3] - 2026-09-16

### Security

- **`mariadb:11.4` was rebuilt upstream**; the pin moved from `sha256:80494b981069…` to `sha256:65ad406b90f2…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`wordpress:7.1.0` was rebuilt upstream**; the pin moved from `sha256:5a93c470ae82…` to `sha256:74103f21d460…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.2] - 2026-09-10

### Fixed

- **The archive is read back before it is called a backup.** The library
  tarball was renamed into place on tar's exit code alone. That code has never
  been a statement about whether the file it produced opens, and the gap is not
  theoretical: an archive truncated after tar had already exited still carries
  exit status 0, and the old condition promoted it, logged `Data backup OK`, and
  pruned older archives around it. Measured on a bench in the image this sidecar
  actually runs — a good archive passes, a blocked destination is refused by
  either condition, and a truncated one is caught only by the read-back.

  One `tar -tzf` between the write and the rename now decides it. The database
  dump is untouched: it is written as `pg_dump | gzip` under `set -o pipefail`,
  where a failure at either end of the pipe already fails the pipeline and
  nothing is renamed.

  Found by a new rule in [fleet-ops](https://github.com/heyvaldemar/fleet-ops)
  that asserts this property across every repository, written after one loop
  turned out to be missing it. Eighteen were.

## [1.8.1] - 2026-09-10

### Security

- **`mariadb:11.4` was rebuilt upstream**; the pin moved from `sha256:611a2fcc5fa7…` to `sha256:80494b981069…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.0] - 2026-09-07

### Added

- **`update.sh`: move between release tags on purpose.** It updates to the latest release (a combination this repository's CI has booted and smoke-tested), refuses to cross a major version unattended, refuses to run over local changes, and names any new required variable before anything has moved. `--dry-run` says what would happen.

  finished backup would have, and it is the newest one, which is exactly what
  the restore script and the end-to-end test pick. Every backup is now written
  to `<name>.partial` and renamed only after the dump succeeds, so the real
  name never exists unless the file behind it is complete. Verified by killing
  a dump in flight: before, the restore path selected a file that failed
  `gzip -t`; after, it finds nothing to select.

## [1.6.0] - 2026-09-04

### Added

- **A shutdown grace period for MariaDB.** Docker stops a container with
  SIGTERM and ten seconds, then SIGKILL. That default is not always enough:
  PostgreSQL has a checkpoint to write, MariaDB has InnoDB to flush, and Redis
  saves its dataset on the way out. Killed halfway, the next start does crash
  recovery, and a Redis holding another application's file locks leaves them
  behind for a person to clear by hand. Sixty seconds now, overridable per
  service with `<PREFIX>_STOP_GRACE_PERIOD` in `.env`. The backup sidecar is
  deliberately left alone: its failure mode is a truncated dump file, which a
  longer grace period does not fix.

## [1.5.0] - 2026-09-03

### Added

- **Per-image version overrides.** Every pin in the `x-images` block is
  now `${<PREFIX>_IMAGE_TAG:-repo:${<PREFIX>_IMAGE_VERSION:-tag@sha256:digest}}`.
  Set `<PREFIX>_IMAGE_VERSION` in `.env` to run a different version of one
  image while every other pin stays as tested (Compose pulls that tag
  without a digest), or `<PREFIX>_IMAGE_TAG` to replace the whole
  reference as before. A deployment that sets neither is unchanged. The
  freshness job, the Trivy matrix and the fleet digest automation resolve
  the nested default before reading a pin. Needs Docker Compose v2.5 or
  newer (2022): v2.0 to v2.4 leave the inner `${...}` unexpanded and
  `docker compose up` fails with an invalid reference instead of
  deploying something unexpected.

## [1.4.0] - 2026-09-02

### Security

- **Container hardening.** Every service runs with
  `security_opt: no-new-privileges:true` (no privilege escalation via
  setuid binaries even if a process escapes its initial capability
  set). Infrastructure containers (the reverse proxy, databases,
  caches, backups) drop every Linux capability and add back only what
  their entrypoints need (bind :80/:443, chown a data directory, drop to
  the service user). Application containers keep the default capability
  set: upstream images assume it, and a wrong guess there is a boot loop
  in production, not a hardening win. CI boots the stack under these
  settings on every push.

## [1.3.0] - 2026-09-02

### Added

- **Resource limits on every service, as `.env`-overridable defaults.**
  Each service now carries memory and CPU limits plus reservations
  (`<SERVICE>_MEMORY_LIMIT`, `_CPU_LIMIT`, `_MEMORY_RESERVATION`,
  `_CPU_RESERVATION`, defaults listed in `.env.example`). Set any of
  them in `.env` and the override survives every `git pull`. The
  defaults are what CI boots the stack under, so they are known to be
  enough for a fresh install; raise a limit if a service is OOM-killed
  under your real load (`docker inspect` shows `OOMKilled=true`).

## [1.2.0] - 2026-09-02

### Fixed

- **A file changing while the data archive is written no longer marks
  the backup as failed.** GNU `tar` exits 1 when a live application
  touched a file mid-read; the archive is complete and usable. The loop
  now treats exit 1 as success (noting it in the log line) and only a
  real `tar` failure (exit 2) produces `FAILED`. CI's archive check now
  reads the file name from the `backup OK` log line instead of racing an
  archive that may still be being written.

### Added

- **`tests/e2e-backup-restore.sh`**: seven end-to-end scenarios against
  the live stack, run by CI on every push and by you locally: the
  required-variable guard fires, a backup is produced, it is a readable
  archive with real dump content (and a readable data `tar.gz` where the
  stack has one), a database outage is reported as `FAILED`, **restore
 replaces database state** (a marker row inserted after the
  baseline backup is gone after restoring it), and pruning removes only
  old files.

## [1.1.0] - 2026-09-02

### Fixed

- **The data backup never ran.** The `tar` step referenced
  `DATA_BACKUP_PATH`, a variable the service does not define, so every
  cycle archived an empty path and moved on; the old loop reported
  nothing. It now archives `DATA_PATH` (the WordPress document root),
  and the new failure reporting is what surfaced this.
- **A failed database dump no longer produces a silent, corrupt backup.**
  The old loop piped the dump into `gzip` and only checked `gzip`'s exit
  status, so a dump that failed halfway (database down, wrong password,
  disk full) still left a small `.gz` that looked like a backup. The loop
  now runs with `pipefail`, logs `Database backup OK: <file> (<bytes>
  bytes)` or `Database backup FAILED` per cycle, keeps a failed dump as
  `<file>.failed` for diagnosis, and prunes only its own files. Retention
  set to `0` disables pruning instead of deleting everything.

### Added

- CI now waits for the first backup cycle and proves the produced
  archive is readable and contains a real dump header (plus a readable
  `tar.gz` for the data backup where the stack has one).

## [1.0.0] - 2026-08-31

First semver release. Brings this template to the fleet standard established
in [keycloak-traefik-letsencrypt-docker-compose](https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose)
v1.2.0.

### Changed (BREAKING for existing deployments)

- **WordPress switched from `bitnami/wordpress:latest` to the official
  `wordpress:7.1.0` image.** Bitnami's public Docker Hub images have been
  frozen since Broadcom's 2025 catalog change: the floating pin would
  have rotted forever. The official image uses different data paths
  (`/var/www/html` vs `/bitnami/wordpress`) and creates the admin via the
  web installer instead of environment variables. ❗ Existing deployments
  cannot switch images in place: see the release notes for the
  migration path (export content, fresh install, import).
- **MariaDB 11.1 (EOL short-term line) → 11.4 LTS**, Traefik 3.2 → 3.7
  (3.2's Docker client cannot talk to Docker Engine 29).
- **All three images pinned by `tag@sha256:digest`** in the compose
  `x-images` block.

### Security

- **Credentials untracked from git.** The tracked `.env` carried
  generated-looking database passwords: rotate them if reused.

### Added

- **Deployment Verification workflow**: shellcheck + actionlint; Trivy
  scans of all three pinned images; weekly `check-pin-freshness` (digest
  drift + WordPress Docker Hub tag lag + Traefik release lag);
  deploy-and-test that boots the full stack and requires the site to
  answer through Traefik.

### Fixed

- Shellcheck findings in both restore scripts.

[Unreleased]: https://github.com/heyvaldemar/wordpress-traefik-letsencrypt-docker-compose/compare/v1.10.38...HEAD
[1.10.38]: https://github.com/heyvaldemar/wordpress-traefik-letsencrypt-docker-compose/compare/v1.10.37...v1.10.38
[1.10.37]: https://github.com/heyvaldemar/wordpress-traefik-letsencrypt-docker-compose/compare/v1.10.36...v1.10.37
[1.10.36]: https://github.com/heyvaldemar/wordpress-traefik-letsencrypt-docker-compose/compare/v1.10.35...v1.10.36
[1.10.35]: https://github.com/heyvaldemar/wordpress-traefik-letsencrypt-docker-compose/compare/v1.10.34...v1.10.35
[1.10.34]: https://github.com/heyvaldemar/wordpress-traefik-letsencrypt-docker-compose/compare/v1.10.33...v1.10.34
[1.10.33]: https://github.com/heyvaldemar/wordpress-traefik-letsencrypt-docker-compose/compare/v1.10.32...v1.10.33
[1.10.32]: https://github.com/heyvaldemar/wordpress-traefik-letsencrypt-docker-compose/compare/v1.10.31...v1.10.32
[1.10.31]: https://github.com/heyvaldemar/wordpress-traefik-letsencrypt-docker-compose/compare/v1.10.30...v1.10.31
[1.10.30]: https://github.com/heyvaldemar/wordpress-traefik-letsencrypt-docker-compose/compare/v1.10.29...v1.10.30
[1.10.29]: https://github.com/heyvaldemar/wordpress-traefik-letsencrypt-docker-compose/compare/v1.10.28...v1.10.29
[1.10.28]: https://github.com/heyvaldemar/wordpress-traefik-letsencrypt-docker-compose/compare/v1.10.27...v1.10.28
[1.10.27]: https://github.com/heyvaldemar/wordpress-traefik-letsencrypt-docker-compose/compare/v1.10.26...v1.10.27
[1.10.26]: https://github.com/heyvaldemar/wordpress-traefik-letsencrypt-docker-compose/compare/v1.10.25...v1.10.26
[1.10.25]: https://github.com/heyvaldemar/wordpress-traefik-letsencrypt-docker-compose/compare/v1.10.24...v1.10.25
[1.10.24]: https://github.com/heyvaldemar/wordpress-traefik-letsencrypt-docker-compose/compare/v1.10.23...v1.10.24
[1.10.23]: https://github.com/heyvaldemar/wordpress-traefik-letsencrypt-docker-compose/compare/v1.10.22...v1.10.23
[1.10.22]: https://github.com/heyvaldemar/wordpress-traefik-letsencrypt-docker-compose/compare/v1.10.21...v1.10.22
[1.10.21]: https://github.com/heyvaldemar/wordpress-traefik-letsencrypt-docker-compose/compare/v1.10.20...v1.10.21
[1.10.20]: https://github.com/heyvaldemar/wordpress-traefik-letsencrypt-docker-compose/compare/v1.10.19...v1.10.20
[1.10.19]: https://github.com/heyvaldemar/wordpress-traefik-letsencrypt-docker-compose/compare/v1.10.18...v1.10.19
[1.10.18]: https://github.com/heyvaldemar/wordpress-traefik-letsencrypt-docker-compose/compare/v1.10.17...v1.10.18
[1.10.17]: https://github.com/heyvaldemar/wordpress-traefik-letsencrypt-docker-compose/compare/v1.10.16...v1.10.17
[1.10.16]: https://github.com/heyvaldemar/wordpress-traefik-letsencrypt-docker-compose/compare/v1.10.15...v1.10.16
[1.10.15]: https://github.com/heyvaldemar/wordpress-traefik-letsencrypt-docker-compose/compare/v1.10.14...v1.10.15
[1.10.14]: https://github.com/heyvaldemar/wordpress-traefik-letsencrypt-docker-compose/compare/v1.10.13...v1.10.14
[1.10.13]: https://github.com/heyvaldemar/wordpress-traefik-letsencrypt-docker-compose/compare/v1.10.12...v1.10.13
[1.10.12]: https://github.com/heyvaldemar/wordpress-traefik-letsencrypt-docker-compose/compare/v1.10.11...v1.10.12
[1.10.11]: https://github.com/heyvaldemar/wordpress-traefik-letsencrypt-docker-compose/compare/v1.10.10...v1.10.11
[1.10.10]: https://github.com/heyvaldemar/wordpress-traefik-letsencrypt-docker-compose/compare/v1.10.9...v1.10.10
[1.10.9]: https://github.com/heyvaldemar/wordpress-traefik-letsencrypt-docker-compose/compare/v1.10.8...v1.10.9
[1.10.8]: https://github.com/heyvaldemar/wordpress-traefik-letsencrypt-docker-compose/compare/v1.10.7...v1.10.8
[1.10.7]: https://github.com/heyvaldemar/wordpress-traefik-letsencrypt-docker-compose/compare/v1.10.6...v1.10.7
[1.10.6]: https://github.com/heyvaldemar/wordpress-traefik-letsencrypt-docker-compose/compare/v1.10.5...v1.10.6
[1.10.5]: https://github.com/heyvaldemar/wordpress-traefik-letsencrypt-docker-compose/compare/v1.10.4...v1.10.5
[1.10.4]: https://github.com/heyvaldemar/wordpress-traefik-letsencrypt-docker-compose/compare/v1.10.3...v1.10.4
[1.10.3]: https://github.com/heyvaldemar/wordpress-traefik-letsencrypt-docker-compose/compare/v1.10.2...v1.10.3
[1.10.2]: https://github.com/heyvaldemar/wordpress-traefik-letsencrypt-docker-compose/compare/v1.10.1...v1.10.2
[1.10.1]: https://github.com/heyvaldemar/wordpress-traefik-letsencrypt-docker-compose/compare/v1.10.0...v1.10.1
[1.10.0]: https://github.com/heyvaldemar/wordpress-traefik-letsencrypt-docker-compose/compare/v1.9.2...v1.10.0
[1.8.6]: https://github.com/heyvaldemar/wordpress-traefik-letsencrypt-docker-compose/compare/v1.8.5...v1.8.6
[1.8.5]: https://github.com/heyvaldemar/wordpress-traefik-letsencrypt-docker-compose/compare/v1.8.4...v1.8.5
[1.8.4]: https://github.com/heyvaldemar/wordpress-traefik-letsencrypt-docker-compose/compare/v1.8.3...v1.8.4
[1.8.3]: https://github.com/heyvaldemar/wordpress-traefik-letsencrypt-docker-compose/compare/v1.8.2...v1.8.3
[1.8.1]: https://github.com/heyvaldemar/wordpress-traefik-letsencrypt-docker-compose/compare/v1.8.0...v1.8.1
[1.8.0]: https://github.com/heyvaldemar/wordpress-traefik-letsencrypt-docker-compose/compare/v1.7.0...v1.8.0
[1.7.0]: https://github.com/heyvaldemar/wordpress-traefik-letsencrypt-docker-compose/compare/v1.6.0...v1.7.0
[1.6.0]: https://github.com/heyvaldemar/wordpress-traefik-letsencrypt-docker-compose/compare/v1.5.0...v1.6.0
[1.5.0]: https://github.com/heyvaldemar/wordpress-traefik-letsencrypt-docker-compose/compare/v1.4.0...v1.5.0
[1.4.0]: https://github.com/heyvaldemar/wordpress-traefik-letsencrypt-docker-compose/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/heyvaldemar/wordpress-traefik-letsencrypt-docker-compose/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/heyvaldemar/wordpress-traefik-letsencrypt-docker-compose/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/heyvaldemar/wordpress-traefik-letsencrypt-docker-compose/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/heyvaldemar/wordpress-traefik-letsencrypt-docker-compose/releases/tag/v1.0.0
