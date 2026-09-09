```
               /$$$$$$$                      /$$  
    (_)       | $$__  $$                    | $$                                (_)  
  <--|-->     | $$  \ $$  /$$$$$$   /$$$$$$$| $$   /$$  /$$$$$$   /$$$$$$     <--|-->
 _   |   _    | $$  | $$ /$$__  $$ /$$_____/| $$  /$$/ /$$__  $$ /$$__  $$   _   |   _  
`\__/ \__/`   | $$  | $$| $$  \ $$| $$      | $$$$$$/ | $$$$$$$$| $$  \__/  `\__/ \__/`  
  `-. .-'     | $$  | $$| $$  | $$| $$      | $$_  $$ | $$_____/| $$          `-. .-'  
     '        | $$$$$$$/|  $$$$$$/|  $$$$$$$| $$ \  $$|  $$$$$$$| $$             '  
              |_______/  \______/  \_______/|__/  \__/ \_______/|__/  
```

This page covers running the app via Docker/Docker Compose. Docker is **not
this project's primary deployment path** — the primary path is plain `node dist/main.js`, which runs identically under `pm2` on Linux/Unix or
under IISNode on Windows (production's own hosting choice). This page exists
as a secondary, best-effort option for anyone who prefers containers.

**Status: reviewed, corrected, and live-verified end-to-end (2026-09-06/07)** —
both the MySQL/MariaDB and SQLite/libSQL paths run clean via `docker compose build`/`docker compose up`, with confirmed healthy Nest
boots, working `/health` responses, and (for SQLite) a confirmed real
write. The SQLite path required a base-image switch (`node:lts-alpine` → `node:lts-slim`) to work around an upstream libSQL/musl bug — see The
build stage and SQLite below. The pre-packaged release zip (see below) was
separately verified end-to-end on 2026-09-07.

There are **two different ways to run this via Docker**, covered separately
below: building from a git clone of this repo, or using the pre-packaged
`Cloud-Storage-Docker` release zip, which needs no git clone at all. If
you downloaded a zip from Releases rather than cloning the repo, skip
straight to "Using the pre-packaged release zip" below.

## Prerequisites

Docker Desktop for Windows, with the WSL2 backend (the default option).
Two things that tripped this up on a clean machine, worth knowing before you
start:

- **Docker Desktop may fail to start with "Virtualization support not
detected"** even on hardware that supports it, if the WSL2/Virtual Machine
Platform Windows features aren't enabled yet. Fix, from an elevated
PowerShell:
  

```
wsl --install
```

This installs both the WSL2 platform and (as a side effect) a default
Ubuntu distribution. **You do not need to complete Ubuntu's first-run
username/password setup** — Docker Desktop's WSL2 backend runs its own
internal lightweight VMs, entirely separate from that default distro. If
the password prompt gives you trouble (e.g. rejects blank/mismatched
input), it's safe to `Ctrl+C` out of it and ignore the distro entirely.

- A restart is required after `wsl --install` before Docker Desktop will
start cleanly. If Task Manager's Performance tab shows CPU virtualization
as "Disabled" even after this, that's a BIOS/UEFI-level setting (Intel
VT-x / AMD-V) that needs enabling separately — not a Windows-feature
problem.
- Docker Desktop requires signing in with a Docker Hub account (a bare
email/password account, or GitHub/Google sign-in — no functional
difference for this project's purposes) before it will run.

## What's already correct

The `Dockerfile` requires no changes. It uses:

```
WORKDIR /home/node
CMD ["node", "dist/main"]
```

This resolves `require.main.filename` to `/home/node/dist/main.js` at
runtime. With the `getAppRootDir()` path-resolution fix in place (see the
main project docs' Config.json Path Resolution section), `getAppRootDir()` correctly climbs from `dist/` back up to `/home/node/` — exactly matching `docker-compose.yml`'s `config.json` mount target:

```
volumes:
  - ./config.json:/home/node/config.json:ro
```

Confirmed via a real build and boot, not just review — see Verification
below.

## What was fixed

`docker-compose.yml` originally specified:

```
image: arkcloudstorage/api
```

As written, this pulls **upstream's published image** rather than building
this fork — silently defeating the purpose of running it at all. **Fixed** to build from this repo's own `Dockerfile` explicitly:

```
build:
  context: .
  dockerfile: Dockerfile
```

The bundled `db` service also originally specified `image: mysql` — **fixed to `image: mariadb:11`** (see the wrong-database-engine finding
under Building and running below for why this matters, not just a naming
preference).

## Building and running (from a git clone)

`docker-compose.yml` defines two services: `db` (a bundled **MariaDB** container — not MySQL, see the note below on why that distinction
matters here — with its own named volume) and `api` (this project, built
from the local `Dockerfile`). Which one you need depends on whether you
already have a database:

**Using the bundled `db` service** (no existing database):

```
git clone https://github.com/bushome/ark-cloud-storage-no-overflow.git
cd ark-cloud-storage-no-overflow
cp config.json.example config.json
# edit config.json — MySQL.Host should be "db" (the compose service name),
# matching whatever MYSQL_DATABASE/MYSQL_ROOT_PASSWORD you set in the
# db service's environment block. Fill in Auth.RegisterClusters too.
docker compose build
docker compose up -d
```

A genuinely fresh `db` volume has no schema on it yet — `api` will fail
with `The table 'Cluster' does not exist` until it's applied, same as any
fresh MySQL/MariaDB deployment of this project (there's no Prisma `migrate dev` auto-apply for this backend, by design — see the main
project docs). Apply it once via:

```
# PowerShell — Get-Content instead of `<`, since PowerShell doesn't
# support bash-style input redirection the same way
Get-Content -Raw prisma\migrations\20241018184046_initial\migration.sql | docker compose exec -T db mariadb -uroot -p<your MYSQL_ROOT_PASSWORD> clouddb
```

```
# bash/Linux
docker compose exec -T db mariadb -uroot -p<your MYSQL_ROOT_PASSWORD> clouddb < prisma/migrations/20241018184046_initial/migration.sql
```

(`-T` disables pseudo-TTY allocation on `exec`, required for piping stdin
correctly.) **The `-p` flag must have the password glued directly to it
with no space** (`-pActualPassword`, not `-p ActualPassword`) — a space
there gets split into two separate arguments by the shell and fails
silently, printing the `mariadb` CLI's help text instead of any error
pointing at the real problem. The placeholder above already reflects this;
just don't add a space when you substitute in your real password.

After this, `api` will connect and register its bootstrap cluster cleanly
on its very next restart attempt.

**Pointing at an existing external database instead** (skip the bundled `db` service entirely):

```
cp config.json.example config.json
# edit config.json — MySQL.Host/Port/User/Password/Database point at your
# real external database, not the "db" service.
docker compose build api
docker compose up api --no-deps
```

`--no-deps` is required here — otherwise Compose still starts `db` anyway
because `api` declares `depends_on: [db]`, even though nothing in this path
actually uses it. An already-provisioned external database (with the
schema already applied via the same `migration.sql`, per the main install
docs) needs none of the bundled-`db` steps above.

**Important: the bundled `db` service's image must be `mariadb`, not `mysql`.** This was originally `image: mysql` and produced a
persistent, non-self-healing `DriverAdapterError: pool failed to retrieve a connection from pool` crash-loop — not a timing issue, a genuine engine
mismatch, since this project's driver (`@prisma/adapter-mariadb`) targets
real MariaDB, and an unpinned `mysql:latest` pull resolved to a MySQL
version incompatible with it at the protocol level. **Fixed** to `image: mariadb:11` (pinned, not `latest`) — verified connecting cleanly
on the very first boot attempt with no delay. If your local copy of this
repo still has `image: mysql`, change it; the environment variables
(`MYSQL_DATABASE`, `MYSQL_ROOT_PASSWORD`) work identically either way.

Either way, a clean boot shows the same Nest startup sequence as any other
deployment target — module initialization, route mapping, cluster
registration, and a `Bootstrap: Server running on http://localhost:<port>` line — just wrapped in Docker's own log prefixing.

To run detached:

```
docker compose up -d
docker compose logs -f     # tail logs
docker compose down        # stop and remove the container(s)
```

## Using the pre-packaged release zip (no git clone required)

If you downloaded `Cloud-Storage-Docker` from this repo's Releases page
rather than cloning the repository, this section is for you instead of
"Building and running" above — the two flows differ in a few real ways,
not just cosmetically.

**What's different about this package**: it ships its own separate `Dockerfile`/`docker-compose.yml` pair (not the repo's root files). The
build itself clones this repo's `main` branch directly inside a build
stage, so there's no need to `git clone` anything yourself first. It also
bundles `clouddb-remap-player` (Windows and Linux binaries) alongside the
Docker files in the same folder, purely for download convenience — the
Docker build itself ignores them via a `.dockerignore` entry, so they
don't get needlessly sent to the Docker daemon on every build.

**One consequence worth knowing**: the build clones whatever is currently
on `main` at build time, not a pinned version. This means an image built
today from an older downloaded zip could pick up commits that happened
after that zip was packaged, with no way to tell from the zip alone
exactly which commit got built. This is a deliberate tradeoff (same
reasoning as a couple of other intentionally-hardcoded values elsewhere in
this project), not an oversight.

**Steps:**

```
# from the folder you extracted the zip into — no git clone needed
cp config.json.example config.json
# edit config.json — same schema as every other deployment target. The
# provided config.json.example already defaults MySQL.Host to "db" and
# Database to "clouddb", matching the bundled db service below; it also
# includes a working SQLite block if you'd rather use that instead. Fill
# in Auth.RegisterClusters either way.
docker compose build
docker compose up -d
```

**A real gotcha if you skip the `cp` step above**: if `docker-compose.yml`'s `./config.json` volume-mount source doesn't exist
yet when you run `docker compose up`, Docker does **not** error — it
silently creates an empty **directory** at that path instead, and mounts
that directory into the container in place of a file. This surfaces as a
confusing crash-loop:

```
EISDIR: illegal operation on a directory, read
```

If you hit this, it means an empty directory named `config.json` got
created on your host. Remove it (`rm -rf config.json` / delete the folder
in Explorer) before copying the real file into place — the two can't
coexist at the same path.

**Applying the schema (MySQL/MariaDB only, same as the from-source flow)**:
the difference here is that `migration.sql` doesn't exist anywhere on your
host in a zip-only setup — there's no git checkout to pull it from. Extract
it from the already-built `api` image first:

```
docker compose cp api:/home/node/prisma/migrations/20241018184046_initial/migration.sql .
```

Then apply it exactly as in the from-source flow above — same `-p` flag
gluing caveat applies here too:

```
# PowerShell
Get-Content -Raw migration.sql | docker compose exec -T db mariadb -uroot -p<your MYSQL_ROOT_PASSWORD> clouddb
```

```
# bash/Linux
docker compose exec -T db mariadb -uroot -p<your MYSQL_ROOT_PASSWORD> clouddb < migration.sql
```

After the schema's applied, restart just the `api` service rather than the
whole stack:

```
docker compose restart api
docker compose ps                              # should show api as "Up (healthy)"
```

A successful `/health` check (`http://localhost:3000/health` by
default, per this package's port — see below) returning
`{"status":"ok","db":"ok",...}` confirms a real database round-trip
succeeded, not just that the process is staying alive.

**Port note**: this package is standardized to port **3000** throughout —
the compose file's port mapping, the `Dockerfile`'s `HEALTHCHECK`, and `config.json.example`'s `Server.Port` all agree on 3000. If you change
`Server.Port` in your own `config.json`, update the compose file's port
mapping to match, same as the from-source flow's port-mismatch note above.

## Configuration

Same `config.json` schema as every other platform regardless of which of
the two flows above you used — configuration is entirely platform-agnostic,
mounted read-only into the container rather than baked into the image:

- `UseMySQL` — `true` for MySQL/MariaDB, `false` for SQLite
- `MySQL.User` / `MySQL.Password` / `MySQL.Database` / `MySQL.ConnectionLimit` — required if `UseMySQL: true`; no safe default, validation hard-fails on
any of these left blank
- `Auth.RegisterClusters` — at least one `{ ClusterId, Secret }` pair
required; also no safe default
- `Server.Port`, `Inventory.BatchWindowMs`, `AuditLog.RetentionDays`,
`AuditLog.DiscordWebhook`, `Logging.Verbose` — all optional, fall back to
defaults if omitted

**`Server.Port` must match `docker-compose.yml`'s port mapping.** The `api` service's `ports:` entry forwards a specific container port to the
host — if your `config.json` sets `Server.Port` to something else (e.g. to
avoid colliding with a production instance already running on the same
host), update the compose file's mapping to match. A mismatch here won't
cause a boot error — the app starts fine and logs the port it's actually
listening on — but the host-side port won't reach it.

## The build stage and SQLite

The Docker build uses `node:lts-slim` (Debian, glibc) — **switched from `node:lts-alpine` on 2026-09-06** after a confirmed, long-standing upstream
bug in libSQL's musl-native binary made SQLite mode unusable under Alpine:

```
Error: Error relocating /home/node/node_modules/@libsql/linux-x64-musl/index.node: fcntl64: symbol not found
    code: 'ERR_DLOPEN_FAILED'
```

This is a known issue (`tursodatabase/libsql-js#91`, still open and
recurring as recently as `prisma/prisma#29114`) — the musl-targeted native
build itself references a glibc-only symbol that doesn't exist in musl
libc. The usual Alpine fix for native-addon issues, `apk add --no-cache libc6-compat`, does **not** resolve this one, since libSQL is already
correctly loading its musl-native build — the bug is inside that build,
not a wrong-binary situation a compatibility shim could paper over.
Switching to a glibc base makes libSQL load its `linux-x64-gnu` build
instead, sidestepping the bug entirely. Verified working end-to-end: clean
boot, schema auto-applied on a fresh file, a real `POST /auth/register` write succeeding, and the resulting `.db` file confirmed on the host
through a bind mount.

`node:lts-slim` still has **no PowerShell and no `scripts/` folder copied
into the build context**, same as Alpine did — this is why `prisma:generate:sqlite` remains a plain cross-platform command
(`prisma generate --schema=prisma/schema.sqlite.prisma`) rather than
routed through the Windows-only `Update-SqliteSchema.ps1` script. This
applies to both the from-source `Dockerfile` and the packaged zip's own
`Dockerfile`, since both build stages have the same limitation.

## What's different from other deployment targets

- No IISNode, no watchdog, no pm2 — Docker's own restart policy (`restart: unless-stopped`, already set on both services) handles the crash-recovery
role that IISNode/watchdog/pm2 play elsewhere.
- `config.json` is mounted in from the host, not copied into the image —
editing it doesn't require a rebuild, just a container restart
(`docker compose restart`).
- No `web.config`, no batch files — purely `docker compose` commands for
start/stop/restart/logs.

## Known findings from live verification (2026-09-06/07)

- `npm clean-install` in the build stage surfaces 4 high-severity `npm audit` findings — confirmed to be the same already-triaged findings
documented in the main project docs' Dependency/Tooling Audit section
(`mariadb`/`deepmerge-ts`/`effect`-via-`prisma`), not anything
Docker-specific.
- The packaged zip's full bundled-`db`-service onboarding path (build →
`EISDIR` gotcha → schema application → healthy boot → real `/health`
round-trip) was verified end-to-end on 2026-09-07, not just reviewed.

## Not yet covered here

- The 4 already-triaged `npm audit` findings were checked against the
original `node:lts-alpine` build and not independently re-run after the
switch to `node:lts-slim` — low risk, since `npm audit` depends only on
`package.json`/`package-lock.json`, not the base OS image.