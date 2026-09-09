```
         _nnnn_                                                                      _nnnn_
        dGGGGMMb                                                                    dGGGGMMb
       @p~qp~~qMb                                                                  @p~qp~~qMb
       M|@||@) M|           /$$       /$$                                          M|@||@) M|
       @,----.JM|          | $$      |__/                                          @,----.JM|
      JS^\__/  qKL         | $$       /$$ /$$$$$$$  /$$   /$$ /$$   /$$           JS^\__/  qKL
     dZP        qKRb       | $$      | $$| $$__  $$| $$  | $$|  $$ /$$/         dZP        qKRb  
    dZP          qKKb      | $$      | $$| $$  | $$| $$  | $$ \  $$$$/         dZP          qKKb
   fZP            SMMb     | $$      | $$| $$  | $$| $$  | $$  >$$  $$        fZP            SMMb
   HZM            MMMM     | $$$$$$$$| $$| $$  | $$|  $$$$$$/ /$$/\  $$       HZM            MMMM
   FqM            MMMM     |________/|__/|__/  |__/ \______/ |__/  \__/       FqM            MMMM
 __| ".        |\dS"qML                                                     __| ".        |\dS"qML
 |    `.       | `' \Zq                                                     |    `.       | `' \Zq
_)      \.___.,|     .'                                                    _)      \.___.,|     .'
\____   )MMMMMP|   .'                                                      \____   )MMMMMP|   .'
     `-'       `--'                                                             `-'       `--'
```

This page covers running the compiled app directly under Node on Linux or
another Unix-like system, using this project's own `watchdog.js` (or, if
preferred, pm2) instead of IISNode. This is a different path from the
Windows/IISNode wiki page and from Docker — no wine, no IIS, no container
required.

**Status: written from the project's existing cross-platform design, not
yet run against a real Linux host.** Everything below follows directly from
how `config.json` path resolution, Prisma's driver adapters, and the
watchdog already work — none of it is Windows-specific by construction —
but this page hasn't had an actual clean-room verification pass the way the
Windows/IISNode and `Deployables/NodeJS/` paths have. Flag anything that
doesn't match reality back to this doc.

## Why this works without changes

Nothing in the compiled app is inherently Windows-only:

- **No native query-engine binary for MySQL/MariaDB.** `engineType = "client"` plus the `@prisma/adapter-mariadb` driver adapter means the query engine
runs as TS/WASM, not a per-platform native binary — this was the whole
point of the driver-adapter migration (see Non-Obvious Architectural
Decisions), and it already gets exercised on Linux today via the Docker
build's `node:lts-slim` stage.
- **No native binding for SQLite either.** `@prisma/adapter-libsql` uses
`@libsql/client`, whose Node bindings are built via `napi-rs` — proper,
stable N-API, not a compiled-at-install-time native addon. See the caveat
below for what this actually means in practice on Linux.
- **Path resolution is anchored to `require.main.filename`, not any
Windows-specific mechanism.** `getAppRootDir()`'s `dirname(dirname(...))` logic (see Config.json Path Resolution section) is plain Node `path` module usage — identical behavior on Linux.
- **No `.env`, no PowerShell dependency in the runtime path.** All
configuration comes from `config.json`; the only PowerShell-dependent
tooling (`Update-SqliteSchema.ps1`) is a dev-time schema-derivation
script, never touched at runtime or in a normal build.
- **The watchdog is plain JS with zero third-party dependencies** — only
Node built-ins (`child_process`, `http`, `path`, `fs`), so it runs
identically on Linux without modification.

## SQLite on Linux: no native build toolchain needed

If running with `UseMySQL: false` (SQLite), this project uses
`@prisma/adapter-libsql` (`@libsql/client` underneath). Unlike an
older-style native addon, `@libsql/client` resolves a pre-built,
platform-specific binary at install time via `optionalDependencies`
(`@libsql/linux-x64-gnu` or `@libsql/linux-x64-musl`, depending on your
distro's libc) — `npm install` fetches the right one automatically. **No
build toolchain (`gcc`/`python3`/`build-essential`) is required for this**,
since there's nothing to compile locally.

**One real caveat worth knowing**: the musl-targeted build
(`@libsql/linux-x64-musl`, used on Alpine and similar musl-based distros)
has a confirmed upstream bug — it references a glibc-only symbol
(`fcntl64`) that doesn't exist in musl libc, causing a
`ERR_DLOPEN_FAILED`/`symbol not found` crash on startup. This is a bug in
how that specific build was linked, not anything this project's code does
wrong, and it's been an open issue upstream since March 2024
(`tursodatabase/libsql-js#91`). If you're on a glibc-based distro (Debian,
Ubuntu, RHEL/Fedora, and most others), this doesn't affect you at all. If
you're specifically on Alpine or another musl-based distro and hit this,
there's no in-place fix — the working alternative is a glibc-based distro
instead (this is exactly why this project's own Docker image uses
`node:lts-slim`, Debian-based, rather than `node:lts-alpine`).

MySQL/MariaDB via `@prisma/adapter-mariadb` has no native binary of any
kind, on any libc — pure WASM, nothing to resolve at install time.

## Prerequisites

- Node.js — match the version used elsewhere in this project's actual
deployments (24.x); confirm via `node --version`.
- No build toolchain needed for either database backend — see above.

## Getting a build

Either build from source or use a precompiled distributable — the same two
options as the Windows path:

**From source:**

```
git clone https://github.com/bushome/ark-cloud-storage-no-overflow.git
cd ark-cloud-storage-no-overflow
npm install
npm run build                 # -> dist/
npm run prisma:generate       # generates BOTH clients (mysql-client + sqlite-client)
```

**From `Deployables/NodeJS/`** (precompiled, checked into the repo) — copy
the folder as-is; skip straight to Configuration below.

## Directory layout

Identical to every other deployment target — `config.json` sits at the app
root, **as a sibling to `dist/`**, not inside it:

```
your-app-directory/
├── dist/
├── generated/
├── watchdog/
├── config.json
├── package.json
└── package-lock.json
```

`node_modules/` also needs to exist here — run `npm install --production` if you copied `Deployables/NodeJS/` rather than building from source
(it doesn't ship `node_modules/`, matching every other deployment target).
This is also the step that pulls down the correct `@libsql/client`
platform-specific binary for whatever Linux distro you're actually
installing on — see the SQLite caveat above.

No `web.config` — that file is IIS-specific and has no effect (and isn't
needed) outside a Windows/IIS environment.

## Configuration

Copy `config.json.example` to `config.json` and fill in the required
fields — same schema as every other platform, since configuration is
entirely platform-agnostic:

- `UseMySQL` — `true` for MySQL/MariaDB, `false` for SQLite
- `MySQL.User` / `MySQL.Password` / `MySQL.Database` / `MySQL.ConnectionLimit` — required if `UseMySQL: true`; no safe default, validation will hard-fail
on any of these left blank
- `SQLite.File` — path to the SQLite database file, if `UseMySQL: false` (use a Linux-style path here — `./data/app.db`, not a Windows path)
- `Auth.RegisterClusters` — at least one `{ ClusterId, Secret }` pair
required; also no safe default
- `Server.Port`, `Inventory.BatchWindowMs`, `AuditLog.RetentionDays`,
`AuditLog.DiscordWebhook`, `Logging.Verbose` — all optional, fall back to
`AppConfigDto`'s defaults if omitted

## Running directly (for a quick check before wiring up supervision)

```
cd your-app-directory
node dist/main.js
```

A clean boot looks the same as on any other platform — Nest module
initialization, route mapping, cluster registration, and a `Bootstrap: Server running on http://localhost:<port>` line. `Ctrl+C` to stop.

## Running under the project's own watchdog (recommended)

This is the same supervisor already validated on the Windows/IISNode and `clouddbSEA` paths — plain Node built-ins, no OS-specific code, so it runs
identically here:

```
cd your-app-directory/watchdog
node watchdog.js
```

Edit `watchdog-config.json`'s `appDir` to point at your app's directory
(absolute path, Linux-style — e.g. `/opt/ark-cloud-storage`), and set `isExe` to `false` (or omit it) — this is the same `node dist/main.js`-style
spawn mode already used by `clouddb` on Windows, unrelated to the SEA-exe-
specific `isExe: true` mode.

The watchdog handles crash-detection and exponential-backoff restart on its
own (see the Watchdog section of the main project docs for the backoff/
crash-window behavior — it's identical here). To keep the watchdog process
itself running across reboots or terminal-close, wrap it in a systemd
service (see "Not yet covered here" below) rather than launching it from an
interactive shell you might close.

## Running under pm2 (alternative)

If you'd rather use a general-purpose Linux process manager instead of this
project's own watchdog — e.g. because you're already running other pm2-
managed services on the same host — that works too:

```
npm install -g pm2
cd your-app-directory
pm2 start dist/main.js --name ark-cloud-storage
pm2 save                      # persist the process list across reboots
pm2 startup                   # generates the correct init/systemd hook for your distro — follow its printed instructions
```

Useful pm2 commands:

```
pm2 logs ark-cloud-storage     # tail logs
pm2 restart ark-cloud-storage  # restart after a config.json or code change
pm2 stop ark-cloud-storage
pm2 delete ark-cloud-storage   # remove from pm2's process list entirely
```

Don't run pm2 and the project's own watchdog against the same child process
at once — pick one, since both are solving the same crash-restart problem
and would conflict rather than reinforce each other.

## What's different from the Windows/IISNode path

- No `web.config`, no IISNode — this is a plain long-running Node process,
supervised by the project's watchdog or pm2 rather than by IIS.
- No batch file for start/stop — direct `node`/signal-based commands, or
pm2/systemd commands, instead.
- Paths in `config.json` (`SQLite.File`, any relative paths) should use
forward slashes.
- Otherwise, identical: same `config.json` schema, same Prisma clients, same
`dist/` build output, same behavior.

## Not yet covered here

- A systemd unit file example for running `watchdog.js` directly (so it
survives reboots without needing pm2 layered on top) — not yet written.
- Distro-specific package names for installing Node.js itself (nvm,
NodeSource, distro repos, etc.) — not yet written per-distro.

## Recovering a lost or new character

If a player loses their character and needs their old storage relinked
to a new one, `clouddb-remap-player` handles this regardless of how
you're running the API — it connects directly to your database, not to
the API process. See the [Recovering a Lost or New Character page](https://github.com/bushome/ark-cloud-storage-no-overflow/wiki/Recovering%E2%80%90a%E2%80%90Lost%E2%80%90or%E2%80%90New%E2%80%90Character) for full usage. It ships as
both a Windows executable and a native Linux binary, so if your API runs
on Linux/Unix or in a container, you can run the Linux binary directly on
that same host.