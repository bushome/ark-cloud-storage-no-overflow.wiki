```
 /$$      /$$            /$$$$$$   /$$$$$$  /$$             /$$$$$$$$ /$$   /$$ /$$$$$$$$
| $$$    /$$$           /$$__  $$ /$$__  $$| $$            | $$_____/| $$  / $$| $$_____/
| $$$$  /$$$$ /$$   /$$| $$  \__/| $$  \ $$| $$            | $$      |  $$/ $$/| $$      
| $$ $$/$$ $$| $$  | $$|  $$$$$$ | $$  | $$| $$            | $$$$$    \  $$$$/ | $$$$$   
| $$  $$$| $$| $$  | $$ \____  $$| $$  | $$| $$            | $$__/     >$$  $$ | $$__/   
| $$\  $ | $$| $$  | $$ /$$  \ $$| $$/$$ $$| $$            | $$       /$$/\  $$| $$      
| $$ \/  | $$|  $$$$$$$|  $$$$$$/|  $$$$$$/| $$$$$$$$      | $$$$$$$$| $$  \ $$| $$$$$$$$
|__/     |__/ \____  $$ \______/  \____ $$$|________/      |________/|__/  |__/|________/
              /$$  | $$                \__/                                              
             |  $$$$$$/                                                                  
              \______/                                                                   
```
This page covers the single-file Windows executable build for cluster
operators — a packaged version of this API using Node's built-in Single
Executable Applications (SEA) feature, aimed at operators who'd rather not
run Node.js directly. Same underlying app as every other deployment
target (plain `node dist/main.js`, Docker) — just packaged differently.

**This is not this project's primary deployment path.** The primary path
is plain `node dist/main.js`, cross-platform under `pm2` (Linux/Unix) or
IISNode (Windows). This exe is a Windows-only packaging option layered on
top of that same source, for operators who want "download one file, run
it" without a Node.js install.

**Status: built, tested, and running in production.** This exe has run
production for this project's own 11+ server cluster. Verified at both the
driver level and the full compiled NestJS app level — decorator
metadata/DI, `@nestjs/schedule` cron registration, the `ws` gateway, and
the full deposit/deduction/audit-log/Discord pipeline all confirmed working
inside the packaged exe.

## Who this is for

Operators running a MySQL/MariaDB-backed cluster (multiple ARK servers
sharing one cloud-storage database) who want to avoid a direct Node.js
install and manage this as a single exe + a `config.json` file, similar to
how most ARK server plugins are configured.

**Not for solo/single-player use** — this target requires an external
MySQL/MariaDB database. If you're running single-player or don't want to
stand up a database, see the [Go-Launcher (Solo Player, SQLite)
page](Standalone-Exe-Deployment-Solo-Player-SQLite) instead.

## What you get

- `cloudstorageapi.exe` — the packaged NestJS app (no Node.js install
  required to run it)
- `watchdog.exe` — a standalone supervisor that relaunches the app exe if
  it crashes, with exponential backoff
- A `config.json` you edit yourself with your MySQL connection details and
  bootstrap cluster credentials
- `clouddb-remap-player.exe` — a separate, standalone tool for relinking
  a player's stored resources to a new PlayerId after a lost/replaced
  character; see [Recovering a Lost or New
  Character](Recovering-a-Lost-or-New-Character) for full usage

## Prerequisites

- Windows (this target is Windows-only — SEA packaging and the bundled
  watchdog are both native Windows binaries)
- An already-provisioned MySQL/MariaDB database, with this project's
  schema applied via `migration.sql` (same manual step required for every
  MySQL/MariaDB deployment of this project — there's no `migrate dev`
  auto-apply, by design)

## Installation

Copy the folder to wherever you want this application to live — **other
than a protected directory like Program Files**. The root drive of
whatever machine hosts your servers is usually a safe, simple choice,
same as any other tool you might already be running alongside your
servers (chat bots, etc.).

## Setup

**This distribution is built for MySQL/MariaDB (cluster) use only — it
does not support SQLite.** If you're looking for a single-server,
no-external-database setup, see the [Standalone Executable (Solo Player,
SQLite) page](Standalone Exe Deployment Solo Player SQLite) instead —
that's a separate distribution.

Edit `config.json` alongside the exe:

1. **Leave `"UseMySQL": true`.** Do not set this to `false` in this
   build — it will not boot on SQLite; that code path isn't supported by
   this package.

2. **Enter your MySQL/MariaDB credentials:**
   ```json
   "MySQL": {
     "Host": "",
     "Port": 3306,
     "User": "",
     "Password": "",
     "Database": "",
     "ConnectionLimit": 50
   }
   ```

3. **Leave the `SQLite` block exactly as shipped.** It's not used by this
   build, but the app validates it on every boot regardless, so it must
   stay present:
   ```json
   "SQLite": {
     "File": "./data/cloudstorage.db"
   }
   ```

4. **Leave the default port assignment as-is** unless something else is
   already using that port on your machine:
   ```json
   "Server": {
     "Port": 3005
   }
   ```

5. **Set your cluster credentials.** Leave `AllowClusterRegistration:
   false` for normal use — only enable it temporarily if you specifically
   need clusters to self-register without adding them here by hand:
   ```json
   "Auth": {
     "AllowClusterRegistration": false,
     "RegisterClusters": [
       { "ClusterId": "your-cluster-id", "Secret": "a-random-secret-key-not-your-admin-password" }
     ]
   }
   ```

6. **Leave the batch window at its default (100ms)** unless you have a
   specific latency reason to change it:
   ```json
   "Inventory": {
     "BatchWindowMs": 100
   }
   ```
   This setting only tunes response staleness for ARK's own engine-level
   duplication race (multiple crafting stations pulling from the same
   storage box simultaneously) — it does **not** eliminate that race by
   itself. The real protection is this API's own atomic deduction check,
   which holds overage at zero regardless of this setting. Raising it
   trades responsiveness (crafting stations may stall or flicker above
   ~250ms) for a slightly wider staleness margin; it doesn't need to be
   raised to prevent duplication. As of ARK v93.15, testing has shown the
   underlying engine race actually got *wider*, not smaller — leave this
   at default unless you have a specific reason not to.

7. **Audit log settings.** In MySQL/MariaDB mode, every deduction request
   is logged, primarily useful for restoring resources lost to a
   withdrawal that never reached its destination. It's also part of the
   dupe-detection system, which only flags sustained withdrawal rates
   exceeding what even the fastest crafting station could produce
   (accounting for crafting skill and ClockFace multipliers) — the
   Discord webhook fires only on that narrow condition, not on ordinary
   multi-station play:
   ```json
   "AuditLog": {
     "RetentionDays": 3,
     "DiscordWebhook": ""
   }
   ```

8. **Verbose logging**, if you need extra console detail for debugging:
   ```json
   "Logging": {
     "Verbose": false
   }
   ```

9. **Enter the same block into every server's `GameUserSettings.ini`** in
   the cluster — identical across all of them:
   ```
   [CloudStorage]
   ID=your-cluster-id
   Secret="a-random-secret-key-not-your-admin-password"
   URL="ws://127.0.0.1:3005"
   ```
   Use `127.0.0.1` for localhost, or the hosting machine's IP if it's
   running elsewhere. The port must match `Server.Port` above (`3005` by
   default).

10. **Check `watchdog-config.json`'s `appDir` field matches wherever you
    actually placed this folder.** It ships set to:
    ```json
    "appDir": "C:\\Cloud-Storage-MySQL-MariaDB"
    ```
    which matches the folder name as it comes inside the zip — so if you
    extract it directly to `C:\` and don't rename the folder, this
    already matches and needs no changes. **But if you place it
    anywhere else, or rename the folder** (per the Installation section
    above, which deliberately doesn't require any specific location),
    you need to update this to match exactly where it actually lives.
    For example, if you placed it at `D:\CloudStorage` instead:
    ```json
    "appDir": "D:\\CloudStorage"
    ```
    Note the doubled backslashes — this is a JSON file, and a single
    backslash would be interpreted as an escape character. Get this
    wrong and `watchdog.exe` will crash-loop with an `ENOENT` error
    trying to launch an exe that isn't where it expects — a real,
    previously-documented failure mode for this project (see the main
    project docs' esbuild SEA Bundling Target section for the original
    instance of this exact bug).


## Running

Run `watchdog.exe` to launch the process monitor. It nests the app inside
the watchdog process and automatically relaunches it if it ever crashes
for any reason.

**Closing the watchdog's console window is not a clean shutdown** — the
watchdog may detect this as a crash and auto-relaunch the app before you
can stop it. To shut down intentionally, close the watchdog process
itself first (e.g. via Task Manager), rather than clicking the window's X
button.

## Config.json path resolution — how it works inside the exe

Node's SEA feature doesn't have a `dist/`-equivalent layer the way plain
`node dist/main.js` does — the exe sits directly at the deployment root,
with `config.json` expected alongside it. This is resolved via
`process.execPath`'s directory, not `process.cwd()`, so **the exe finds
its config correctly regardless of which folder you launch it from** —
confirmed by testing a launch from a completely unrelated working
directory. In practice this only matters if you ever run the exe manually
outside the watchdog; the watchdog already sets the correct working
directory for you via its own `appDir`/`cwd` handling.

## Recovering after a lost or new character

If a player loses their character and is forced to make a new one, their
old character's `PlayerId` no longer matches the new one — and since
storage is tied to `PlayerId`, their previously stored resources become
unreachable under the new character.

`clouddb-remap-player.exe` (a separate, standalone tool — not part of
`cloudstorageapi.exe`) fixes this, and supports MySQL/MariaDB clusters as
well as the solo-player SQLite target:

1. Run it and choose MySQL/MariaDB when it asks which database you're
   using (or pass `-mysql` on the command line to skip that prompt).
2. Enter your database connection details when prompted — host, port,
   user, password, database name.
3. It lists the `PlayerId`s it already has stored data for (with row
   counts), so the affected player can be identified without needing to
   already have their old ID written down.
4. Get the player's new `PlayerId` in-game via the `showmyadminmanager`
   console command — it's listed next to their character name.
5. Provide both IDs to relink the old resources to the new character.

Once relinked, the resources become available again the next time that
player places storage boxes and opens them to sync.

**On first successful connection, it offers to save those connection
details** to a file named `remap-player-credentials.json` next to
itself, so you won't need to re-enter them on future runs. Delete that
file any time you want to be asked again (for example, after rotating
the database password).

**Backup works differently here than for SQLite.** There's no single
database file to copy for a networked database, so the tool instead
dumps the entire `DedicatedStorage` table as a plain `.sql` script
(`INSERT ... ON DUPLICATE KEY UPDATE`, so replaying it restores original
amounts even if a row still exists) before making any change. This is a
safety net for manual recovery via any MySQL client, not a one-click
restore the way a SQLite file copy is — worth knowing before relying on
it.

## Known limitations

- **No SQLite support in this build.** The SQLite configuration block
  exists in `config.json` only because it's required scaffolding the app
  validates on every boot — it's inert under this target. If you want
  SQLite, use the
  [Go-Launcher target](Standalone Exe Deployment Solo Player SQLite)
  instead.
- **Duplication race condition** — see the batch-window note in Setup
  above for the full explanation. Short version: this is a known ARK
  engine-level issue, mitigated the same way on every deployment target
  (an atomic deduction gate), not something specific to this packaging.
- **Manual schema application required on a fresh database** — same as
  any MySQL/MariaDB deployment of this project; there's no auto-apply.

## Building it yourself

Build-from-source instructions for this packaging (esbuild bundling, SEA
config, `postject` injection) aren't publicly available at this time.
Pre-built releases under this repo's Releases are the current supported
way to get this exe. This may change in the future.
