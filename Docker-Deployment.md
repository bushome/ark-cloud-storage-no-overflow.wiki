This page covers running the app via Docker/Docker Compose. Docker is **not
this project's primary deployment target** — production runs on Windows via
IISNode (see the Windows/IISNode page), and this fork is otherwise primarily
tested there and via the Linux/Unix pm2/watchdog path. This page exists as a
secondary, best-effort option for anyone who prefers containers.

**Status: the `Dockerfile` and `docker-compose.yml` have been reviewed and
corrected, but not live-verified end-to-end** — no Docker Desktop installed
on the dev workstation at time of writing. The reasoning below is sound
(the Dockerfile's path assumptions were checked directly against the
project's actual `getAppRootDir()` behavior), but treat this as
review-verified rather than run-verified until someone actually executes
`docker compose up` against it and confirms a clean boot.

## What's already correct

The `Dockerfile` requires no changes. It uses:

WORKDIR /home/node
CMD ["node", "dist/main"]


This resolves `require.main.filename` to `/home/node/dist/main.js` at
runtime. With the `getAppRootDir()` path-resolution fix in place (see the
main project docs' Config.json Path Resolution section), `getAppRootDir()`
correctly climbs from `dist/` back up to `/home/node/` — exactly matching
`docker-compose.yml`'s `config.json` mount target:
```yaml
volumes:
  - ./config.json:/home/node/config.json:ro
```

So `config.json` resolution inside the container works the same way it does
on every other deployment target, with no container-specific handling
needed.

## What was fixed

`docker-compose.yml` originally specified:
```yaml
image: arkcloudstorage/api
```

As written, this pulls **upstream's published image** rather than building
this fork — silently defeating the purpose of running it at all; anyone
using this file as-is would have been running unmodified upstream code
with none of this fork's fixes (no-overflow clamp, dupe detection, the
auth-race fix, etc.), without any indication that's what was happening.

**Fixed** to build from this repo's own `Dockerfile` explicitly:
```yaml
build:
  context: .
  dockerfile: Dockerfile
```

## Building and running

```bash
git clone https://github.com/bushome/ark-cloud-storage-no-overflow.git
cd ark-cloud-storage-no-overflow
cp config.json.example config.json
# edit config.json — fill in MySQL credentials and at least one
# Auth.RegisterClusters entry; see Configuration below
docker compose build
docker compose up
```

A clean boot should show the same Nest startup sequence as any other
deployment target — module initialization, route mapping, cluster
registration, and a `Bootstrap: Server running on http://localhost:<port>`
line — just wrapped in Docker's own log prefixing.

To run detached:
```bash
docker compose up -d
docker compose logs -f     # tail logs
docker compose down        # stop and remove the container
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

If running MySQL/MariaDB in a separate container (rather than pointing at
an existing external database), point `MySQL.Host` at that container's
service name within the same Docker network — `docker-compose.yml` doesn't
currently bundle a MySQL/MariaDB service of its own, only the API
container itself, so an external or separately-composed database is
assumed.

## The build stage and why it matters for SQLite

The Docker build uses `node:lts-alpine`, which has **no PowerShell and no
`scripts/` folder copied into the build context** — this is why
`prisma:generate:sqlite` is a plain cross-platform command
(`prisma generate --schema=prisma/schema.sqlite.prisma`) rather than routed
through the Windows-only `Update-SqliteSchema.ps1` script. `npm run
prisma:generate` (both the MySQL and SQLite sub-commands) works identically
in this Alpine build stage as it does on Windows or Linux directly.

If running with `UseMySQL: false` (SQLite), be aware `better-sqlite3` is a
native addon and needs to compile successfully inside the Alpine build
stage — Alpine uses musl libc rather than glibc, which occasionally causes
native-addon build issues that don't show up on other Linux distros. Not
yet hit in practice here, since production only runs `UseMySQL: true` and
this path hasn't been exercised — flag it if it comes up.

## What's different from other deployment targets

- No IISNode, no watchdog, no pm2 — Docker's own restart policy (configure
  `restart: unless-stopped` or similar in `docker-compose.yml` if not
  already set) handles the crash-recovery role that IISNode/watchdog/pm2
  play elsewhere.
- `config.json` is mounted in from the host, not copied into the image —
  editing it doesn't require a rebuild, just a container restart
  (`docker compose restart`).
- No `web.config`, no batch files — purely `docker compose` commands for
  start/stop/restart/logs.

## Not yet covered here

- A bundled MySQL/MariaDB service definition in `docker-compose.yml`, for
  a fully self-contained single-command stack — currently assumes an
  external database.
- Verification that the Alpine build stage correctly compiles
  `better-sqlite3` for the SQLite path — not yet tested.
- Live end-to-end verification of this entire page — see Status note above.