> **Status: unconfirmed.** This page documents the expected deployment path based
> on code review, not a verified run. Nothing in this fork's changes since the
> original Windows/IISNode adaptation is believed to be Windows-specific, and the
> upstream project this fork is based on is reportedly run in production on
> Linux/Unix by its own maintainer — but that hasn't been tested against *this*
> fork's current codebase on an actual Linux/Unix host. If you run this on Linux
> or Unix, please report back (working or not) so this page can be updated from
> "should work" to "confirmed."

## Why this should work

Unlike the [Windows/IISNode deployment](./Windows-IISNode-Deployment), this
fork has no dependency on IIS/IISNode itself — that's a hosting layer, not
something baked into the application code. The pieces that matter for
portability:

- **Configuration** (`config.json`) is read via plain Node `fs`/`JSON.parse`
  with no native path assumptions — nothing platform-specific in how
  `UseMySQL`, `MySQL.*`/`SQLite.*`, `Server.Port`, `Auth.*`, etc. are loaded.
- **`Server.Port` wiring** falls back to `process.env.PORT || config.Server.Port`
  — on Windows, IISNode sets `process.env.PORT`; on Linux/Unix under a process
  manager, `config.Server.Port` would be the effective source instead, with no
  code change needed either way.
- **Prisma driver adapters** (`@prisma/adapter-mariadb` /
  `@prisma/adapter-better-sqlite3`, both with `engineType = "client"`) mean
  there is no native `.node` query-engine binary for either backend — the
  original motivation for choosing this setup was Windows file-locking, but the
  side effect is that there's no platform-specific binary to worry about on
  Linux/Unix either.
- **The watchdog** (`watchdog/watchdog.js`) is plain Node.js — it spawns a
  child process and does HTTP health checks, none of which is OS-specific. Only
  the *launch* mechanism (a `.bat` file, Task Scheduler) is Windows-specific,
  not the watchdog script itself.

## Expected deployment path

Since there's no IIS/IISNode equivalent to lean on, the expected approach is to
run the compiled app directly under a process manager — **pm2** is the
suggested candidate (widely used, handles daemonization, log capture, and
restart-on-crash out of the box), though the project's own watchdog can also
be used standalone if pm2's crash-recovery is considered redundant with it.

1. **Install dependencies and build**, same as the Windows path:
   ```bash
   npm install
   npm run prisma:generate      # generates both mysql-client and sqlite-client
   npm run build                # nest build -> dist/
   ```

2. **Deploy the required artifacts** alongside `dist/`:
   - `config.json` (see main config reference — schema is identical to Windows)
   - `generated/` (the Prisma-generated client output — required at runtime)
   - `watchdog/` (if using the built-in watchdog instead of/alongside pm2)

3. **Run under pm2** (illustrative — untested):
   ```bash
   pm2 start dist/main.js --name ark-cloud-storage
   pm2 save
   pm2 startup     # generates the systemd/init unit for boot-time auto-start
   ```
   If instead running the project's own watchdog directly:
   ```bash
   node watchdog/watchdog.js
   ```
   and using pm2 (or systemd directly) only to keep *that* process alive across
   reboots.

4. **Point `GameUserSettings.ini`** at this instance's WS endpoint, same as any
   other deployment — the mod itself polls for the endpoint and reconnects
   automatically regardless of what's hosting the API.

## Open questions / things to verify on a real Linux/Unix host

- Does `better-sqlite3`'s bundled native dependency (pulled in transitively by
  `@prisma/adapter-better-sqlite3`) build/install cleanly on the target distro
  without extra toolchain setup? This wasn't a concern on Windows because the
  driver-adapter migration was specifically done to avoid native-binary
  headaches there, but SQLite's adapter still needs its own native piece
  underneath — worth confirming this doesn't reintroduce a compile-from-source
  step on Linux.
- Does `pm2 start` correctly forward `process.env.PORT` behavior the same way
  IISNode does, or does `config.Server.Port` end up being the only effective
  path on Linux? (Expected to be the latter, which is fine — just worth
  confirming which one actually wins in practice.)
- File permissions for the SQLite file path (`SQLite.File` in config.json) and
  for the audit-log/database file locations generally, under whatever user
  pm2/systemd runs the process as.
- Whether the watchdog's own health-check HTTP call and restart/backoff logic
  behaves identically under Linux's process semantics (`child.on('exit')`
  should be portable, but this hasn't been exercised outside Windows).

## Alternative: Docker

The upstream project this fork is based on ships a `Dockerfile` and
`docker-compose.yml`, documented in [its README](https://github.com/ark-cloud-storage/api)
as the recommended getting-started path. This fork inherited both files
unmodified from upstream and — until now — hadn't touched them since adapting
the project to Windows/IISNode.

Both files needed patching to line up with this fork's `config.json`
migration and dual-schema Prisma setup:

- **`Dockerfile`**: the original only ran `npx prisma generate` against a
  single schema and never copied the `generated/` output folder into the
  final image at all — since this fork's Prisma client output lives outside
  `node_modules` (confirmed via `database.service.ts`'s
  `../../../generated/mysql-client` import path, which resolves correctly
  under `dist/`'s mirrored directory structure), that would have shipped a
  container with no usable Prisma client. Patched to run
  `npm run prisma:generate` (builds both clients) and copy `generated/`
  into the run stage. Also added a `HEALTHCHECK` against the app's own
  `GET /health` route — Docker's `restart: unless-stopped` policy plus this
  health check covers both the crash and hang cases the Windows watchdog
  handles separately; the watchdog script itself isn't used inside the
  container.
- **`docker-compose.yml`**: the original set `DATABASE_URL` and
  `REGISTER_CLUSTERS` as environment variables on the `api` service — both
  were removed from this fork when `.env`/`@nestjs/config` was retired.
  Patched to bind-mount a `config.json` file instead, alongside a
  MySQL-mode example config matching the compose file's `db` service
  (`Host: db`, matching the compose network's service name).

**Still needs verifying, not yet done:**
- The upstream install instructions' migration command
  (`docker-compose run --rm api npx prisma migrate deploy`) needs a schema
  flag now that two schemas exist —
  `--schema=prisma/schema.mysql.prisma` (or the sqlite equivalent) — not yet
  confirmed against this fork's actual migration files.
- No SQLite-mode compose variant exists yet. If one gets added later, note
  that the SQLite file path resolves relative to `require.main.filename`'s
  directory (i.e. inside the container's `dist/` folder by default) and
  would need an explicit volume mount, or the database disappears whenever
  the container is recreated.
- None of this has been built or run — patched by reading the code, not by
  testing a container. Treat it with the same "should work, unconfirmed"
  status as the rest of this page until someone actually runs
  `docker compose up`.

**Audience note**: most operators of this mod are likely using the original
developer's own cloud-storage service rather than this fork, and this repo
isn't currently linked anywhere except the upstream engine-race bug thread —
so real-world Docker usage here is expected to be rare for now. This section
exists so the option is documented and available if/when someone needs it,
not because it's an actively requested or heavily-tested path.

## Relationship to the standalone-exe effort

This page is independent of the `Standalone-Exe/config.json` plan
(the Node SEA packaging effort, currently on hold). That work is aimed at a
zero-setup single-executable distribution; this page is for operators who
already run Linux/Unix infrastructure and want to run the compiled app
directly via Node + a process manager, without needing a packaged executable
at all. The two efforts share no blocking dependency on each other.
