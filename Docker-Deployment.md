This page covers running the app via Docker/Docker Compose. Docker is **not
this project's primary deployment path** — the primary path is plain
`node dist/main.js`, which runs identically under `pm2` on Linux/Unix or
under IISNode on Windows (production's own hosting choice). This page exists
as a secondary, best-effort option for anyone who prefers containers.

**Status: reviewed, corrected, and live-verified end-to-end (2026-09-06)** —
`docker compose build` and `docker compose up` both run clean against a real
external MySQL/MariaDB database, with a confirmed healthy Nest boot and a
working `/health` response reachable from the host.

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

## Building and running

`docker-compose.yml` defines two services: `db` (a bundled MySQL container,
with its own named volume) and `api` (this project, built from the local
`Dockerfile`). Which one you need depends on whether you already have a
database:

**Using the bundled `db` service** (no existing database):
```bash
git clone https://github.com/bushome/ark-cloud-storage-no-overflow.git
cd ark-cloud-storage-no-overflow
cp config.json.example config.json
# edit config.json — MySQL.Host should be "db" (the compose service name),
# matching whatever MYSQL_DATABASE/MYSQL_ROOT_PASSWORD you set in the
# db service's environment block. Fill in Auth.RegisterClusters too.
docker compose build
docker compose up
```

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
actually uses it.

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

## The build stage and SQLite

The Docker build uses `node:lts-alpine`, which has **no PowerShell and no
`scripts/` folder copied into the build context** — this is why
`prisma:generate:sqlite` is a plain cross-platform command
(`prisma generate --schema=prisma/schema.sqlite.prisma`) rather than routed
through the Windows-only `Update-SqliteSchema.ps1` script. Confirmed
working: both `prisma:generate:mysql` and `prisma:generate:sqlite` complete
cleanly in this build stage.

The SQLite backend now runs on `@prisma/adapter-libsql` (`@libsql/client`),
not `better-sqlite3` — libSQL's Node bindings are proper N-API (via
`napi-rs`), which sidesteps the class of native-addon/musl-libc build
friction that Alpine sometimes causes for older `node::ObjectWrap`-style
addons. Not yet specifically exercised in this Alpine build stage (today's
verification ran `UseMySQL: true` only) — flag it if a SQLite-in-Docker run
surfaces anything.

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

- Verification of the `UseMySQL: false` (SQLite/libSQL) path inside the
  Alpine build stage.
- Verification using the bundled `db` service specifically (today's test
  used an external database via `--no-deps`).
