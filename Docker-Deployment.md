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
this project's primary deployment path** — the primary path is plain
`node dist/main.js`, which runs identically under `pm2` on Linux/Unix or
under IISNode on Windows (production's own hosting choice). This page exists
as a secondary, best-effort option for anyone who prefers containers.

**Status: reviewed, corrected, and live-verified end-to-end (2026-09-06,
MySQL re-confirmed against the current base image 2026-09-07)** — both
the MySQL/MariaDB and SQLite/libSQL paths run clean via `docker compose build`/`docker compose up`, with confirmed healthy Nest
boots, working `/health` responses, and (for SQLite) a confirmed real
write. The SQLite path required a base-image switch (`node:lts-alpine` → `node:lts-slim`) to work around an upstream libSQL/musl bug — see The
build stage and SQLite below.

## Prerequisites

Docker Desktop for Windows, with the WSL2 backend (the default option).
Two things that tripped this up on a clean machine, worth knowing before you
start:

- **Docker Desktop may fail to start with "Virtualization support not
  detected"** even on hardware that supports it, if the WSL2/Virtual Machine
  Platform Windows features aren't enabled yet. Fix, from an elevated
  PowerShell:
  ```powershell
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
main project docs' Config.json Path Resolution section), `getAppRootDir()`
correctly climbs from `dist/` back up to `/home/node/` — exactly matching
`docker-compose.yml`'s `config.json` mount target:
```yaml
volumes:
  - ./config.json:/home/node/config.json:ro
```
Confirmed via a real build and boot, not just review — see Verification
below.

## What was fixed

`docker-compose.yml` originally specified:
```yaml
image: arkcloudstorage/api
```
As written, this pulls **upstream's published image** rather than building
this fork — silently defeating the purpose of running it at all. **Fixed**
to build from this repo's own `Dockerfile` explicitly:
```yaml
build:
  context: .
  dockerfile: Dockerfile
```

The bundled `db` service also originally specified `image: mysql` —
**fixed to `image: mariadb:11`** (see the wrong-database-engine finding
under Building and running below for why this matters, not just a naming
preference).

## Building and running

`docker-compose.yml` defines two services: `db` (a bundled **MariaDB**
container — not MySQL, see the note below on why that distinction
matters here — with its own named volume) and `api` (this project, built
from the local `Dockerfile`). Which one you need depends on whether you
already have a database:

**Using the bundled `db` service** (no existing database):
```bash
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
fresh MySQL/MariaDB deployment of this project (there's no Prisma
`migrate dev` auto-apply for this backend, by design — see the main
project docs). Apply it once via:
```powershell
# PowerShell — Get-Content instead of `<`, since PowerShell doesn't
# support bash-style input redirection the same way
  Get-Content -Raw prisma\migrations\20241018184046_initial\migration.sql | docker compose exec -T db mariadb -uroot -pYOUR_MYSQL_ROOT_PASSWORD clouddb
```
```bash
# bash/Linux
docker compose exec -T db mariadb -uroot -pYOUR_MYSQL_ROOT_PASSWORD clouddb < prisma/migrations/20241018184046_initial/migration.sql
```
    NOTE: mariadb's -p flag requires the password glued directly to it
    with no space (-pActualPassword). A placeholder written with a space
    (-p<your password>) gets split into separate arguments by the shell
    and silently fails — you'll get mariadb's own help/usage text dumped
    to the console instead of any error pointing at the real problem.
    Confirmed via direct testing, not theoretical.

(`-T` disables pseudo-TTY allocation on `exec`, required for piping stdin
correctly.) After this, `api` will connect and register its bootstrap
cluster cleanly on its very next restart attempt.

**Pointing at an existing external database instead** (skip the bundled
`db` service entirely):
```bash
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

**Important: the bundled `db` service's image must be `mariadb`, not
`mysql`.** This was originally `image: mysql` and produced a
persistent, non-self-healing `DriverAdapterError: pool failed to retrieve
a connection from pool` crash-loop — not a timing issue, a genuine engine
mismatch, since this project's driver (`@prisma/adapter-mariadb`) targets
real MariaDB, and an unpinned `mysql:latest` pull resolved to a MySQL
version incompatible with it at the protocol level. **Fixed** to
`image: mariadb:11` (pinned, not `latest`) — verified connecting cleanly
on the very first boot attempt with no delay. If your local copy of this
repo still has `image: mysql`, change it; the environment variables
(`MYSQL_DATABASE`, `MYSQL_ROOT_PASSWORD`) work identically either way.

Either way, a clean boot shows the same Nest startup sequence as any other
deployment target — module initialization, route mapping, cluster
registration, and a `Bootstrap: Server running on http://localhost:<port>`
line — just wrapped in Docker's own log prefixing.

To run detached:
```bash
docker compose up -d
docker compose logs -f     # tail logs
docker compose down        # stop and remove the container(s)
```
## Self-sufficient package (no git clone required)

[#self-sufficient-package](#self-sufficient-package)

A pre-packaged `Cloud-Storage-Docker` zip is available under this repo's
Releases, for anyone who wants to run this via Docker without cloning the
repo at all. It contains its own `Dockerfile` and `docker-compose.yml` —
genuinely different files from this repo's own root copies, not just a
renamed duplicate.

**How it differs**: the packaged `Dockerfile` clones this repo's `main`
branch directly inside the build (a dedicated `source` stage using
`alpine/git`), rather than expecting the actual source to already be
present in the local build context the way the repo's own root
`Dockerfile` does. This means the zip's two files are all you need —
`docker compose build` pulls everything else it needs from GitHub during
the build itself.

**Deliberately tracks `main`, not a pinned release** — every build of
this package gets whatever the latest fixes on `main` are, at the cost
of the image not being perfectly reproducible against a specific
packaged zip's date. Given Docker is this project's secondary path
already, that tradeoff was chosen over the extra maintenance of pinning
and bumping a version reference before every release.

**Usage is otherwise identical** to the git-clone path above — same
`config.json` (an example is included in the zip), same bundled-`db`
service or external-database choice, same migration step for a fresh
database. The only thing that's different is skipping the `git clone`
step entirely.

**Two things worth knowing if you're troubleshooting**:
- This package also bundles `clouddb-remap-player` (Windows and Linux
  binaries) — see the [Recovering a Lost or New Character
  page](Recovering-a-Lost-or-New-Character). These are unrelated to the
  Docker build itself and excluded from the build context via
  `.dockerignore`.
- If you're developing against a local checkout of this repo, use the
  git-clone path and the repo's own root `Dockerfile`, not this package
  — the packaged version always pulls from GitHub and will not reflect
  any local, uncommitted changes.

**Verified end-to-end (2026-09-07)**: full bundled-`db`-service path
tested from a genuinely fresh clone-inside-build (not an existing local
checkout) — clean build with the `source` stage's clone step confirmed
actually running, the `EISDIR` config-mount gotcha and the fresh-database
migration step both hit and resolved exactly as documented above, and a
stable `Up (healthy)` container with a working `/health` endpoint
(`{"status":"ok","db":"ok",...}`) confirming a real database round-trip,
not just a process staying alive.

## Configuration

Same `config.json` schema as every other platform — configuration is
entirely platform-agnostic, mounted read-only into the container rather
than baked into the image:

- `UseMySQL` — `true` for MySQL/MariaDB, `false` for SQLite
- `MySQL.User` / `MySQL.Password` / `MySQL.Database` / `MySQL.ConnectionLimit`
  — required if `UseMySQL: true`; no safe default, validation hard-fails on
  any of these left blank
- `Auth.RegisterClusters` — at least one `{ ClusterId, Secret }` pair
  required; also no safe default
- `Server.Port`, `Inventory.BatchWindowMs`, `AuditLog.RetentionDays`,
  `AuditLog.DiscordWebhook`, `Logging.Verbose` — all optional, fall back to
  defaults if omitted

**`Server.Port` must match `docker-compose.yml`'s port mapping.** The
`api` service's `ports:` entry (`127.0.0.1:3000:3000` by default) forwards
a specific container port to the host — if your `config.json` sets
`Server.Port` to something else (e.g. to avoid colliding with a production
instance already running on 3000 on the same host), update the compose
file's mapping to match, e.g. `127.0.0.1:3005:3005`. A mismatch here won't
cause a boot error — the app starts fine and logs the port it's actually
listening on — but the host-side port won't reach it.

NOTE: The packaged zip's config.json.example defaults to the bundled-db-service
values already: MySQL.Host: "db", Database: "clouddb", User: "root" — matching this page's own walkthrough exactly, so no manual translation needed for that path specifically. It also includes a real, usable SQLite block (not just required-but-inert scaffolding), since this Docker package supports both backends, unlike the MySQL-only SEA exe.

## The build stage and SQLite

The Docker build uses `node:lts-slim` (Debian, glibc) — **switched from
`node:lts-alpine` on 2026-09-06** after a confirmed, long-standing upstream
bug in libSQL's musl-native binary made SQLite mode unusable under Alpine:

```
Error: Error relocating /home/node/node_modules/@libsql/linux-x64-musl/index.node: fcntl64: symbol not found
    code: 'ERR_DLOPEN_FAILED'
```

This is a known issue (`tursodatabase/libsql-js#91`, still open and
recurring as recently as `prisma/prisma#29114`) — the musl-targeted native
build itself references a glibc-only symbol that doesn't exist in musl
libc. The usual Alpine fix for native-addon issues, `apk add --no-cache
libc6-compat`, does **not** resolve this one, since libSQL is already
correctly loading its musl-native build — the bug is inside that build,
not a wrong-binary situation a compatibility shim could paper over.
Switching to a glibc base makes libSQL load its `linux-x64-gnu` build
instead, sidestepping the bug entirely. Verified working end-to-end: clean
boot, schema auto-applied on a fresh file, a real `POST /auth/register`
write succeeding, and the resulting `.db` file confirmed on the host
through a bind mount.

`node:lts-slim` still has **no PowerShell and no `scripts/` folder copied
into the build context**, same as Alpine did — this is why
`prisma:generate:sqlite` remains a plain cross-platform command
(`prisma generate --schema=prisma/schema.sqlite.prisma`) rather than
routed through the Windows-only `Update-SqliteSchema.ps1` script.

## What's different from other deployment targets

- No IISNode, no watchdog, no pm2 — Docker's own restart policy (`restart:
  unless-stopped`, already set on both services) handles the crash-recovery
  role that IISNode/watchdog/pm2 play elsewhere.
- `config.json` is mounted in from the host, not copied into the image —
  editing it doesn't require a rebuild, just a container restart
  (`docker compose restart`).
- No `web.config`, no batch files — purely `docker compose` commands for
  start/stop/restart/logs.

## Known findings from live verification (2026-09-06)

- `npm clean-install` in the build stage surfaces 4 high-severity `npm
  audit` findings — confirmed to be the same already-triaged findings
  documented in the main project docs' Dependency/Tooling Audit section
  (`mariadb`/`deepmerge-ts`/`effect`-via-`prisma`), not anything
  Docker-specific.

## Not yet covered here

- The 4 already-triaged `npm audit` findings were checked against the
original `node:lts-alpine` build and not independently re-run after the
switch to `node:lts-slim` — low risk, since `npm audit` depends only on
`package.json`/`package-lock.json`, not the base OS image.

**Update (2026-09-07):** the MySQL/MariaDB path has since been explicitly
re-verified against the current `node:lts-slim` image — clean boot,
correct MariaDB connection, cluster registration, and a healthy `/health`
response. The base-image switch had no MySQL-side implications, as
expected.

## Recovering a lost or new character

If a player loses their character and needs their old storage relinked
to a new one, `clouddb-remap-player` handles this regardless of how
you're running the API — it connects directly to your database, not to
the API process. See the [Recovering a Lost or New Character
page](https://github.com/bushome/ark-cloud-storage-no-overflow/wiki/Recovering%E2%80%90a%E2%80%90Lost%E2%80%90or%E2%80%90New%E2%80%90Character) for full usage. It ships as
both a Windows executable and a native Linux binary, so if your API runs
on Linux/Unix or in a container, you can run the Linux binary directly on
that same host.