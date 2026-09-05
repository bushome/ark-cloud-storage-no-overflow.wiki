## Setup of Internet Information Services

If you are running a private cluster and have Internet Information Services already installed on your private host, you can run the Node.js app under that framework.

- Install the IIS service under the add/remove Windows components.
- Install the iisnode module for IIS -> https://github.com/Azure/iisnode. Once installed, open the IIS Services manager and look under Modules — you should see iisnode listed. Close the IIS Manager; that's just a validation check to confirm it installed.
- Install URL Rewrite -> https://www.iis.net/downloads/microsoft/url-rewrite. Open IIS Manager, select the server node (top of the tree), double-click Feature Delegation, set Handler Mappings to Read/Write, close IIS Manager. Open an administrative PowerShell window and run: Enable-WindowsOptionalFeature -Online -NoRestart -FeatureName IIS-Websockets
 Re-open IIS Manager -> Modules and confirm the WebSockets module installed. Close IIS Manager.

Now navigate to `C:\Program Files\iisnode\www\` and create a folder called `clouddb`. This is where the Node.js application will run from.

## Choosing a Database: MySQL/MariaDB or SQLite

This app supports two database backends, selected via `config.json` rather than separate builds. You don't need to install MariaDB at all if you just want a lightweight, self-contained setup — SQLite needs no external database server and stores its data in a single file alongside the app.

**Use SQLite if:** you're running a smaller/simpler setup and don't want to manage a separate database server.
**Use MySQL/MariaDB if:** you're running a larger cluster and want a standalone SQL database engine (recommended for heavier concurrent write volume).

### Setup of MariaDB SQL Engine (skip this section if using SQLite)

Install and set up MariaDB -> https://mariadb.org/download/?t=mariadb&p=mariadb&r=12.3.3&os=windows&cpu=x86_64&pkg=msi&mirror=globotech. Video reference if needed: https://www.youtube.com/watch?v=dHhoCvDVQP0

Once installed, open the HeidiSQL client, connect to your local instance using the root password you set during install, and create a `utf8mb4_general_ci` database named `clouddb`.

Grab the `migration.sql` file from the repository under `prisma/migrations/`. Double-clicking it opens the query in Heidi. **Before executing it, make sure the `clouddb` database is selected**, otherwise the tables will be created under the wrong database. Once the tables are created, you can close Heidi.

## Deploying the Node.js Application

You'll find a `dist` folder in the repository source files — a pre-compiled Node.js application ready to drop in and run. You'll also need the `generated` folder (Prisma's generated client output), the `watchdog` folder (the crash/hang supervisor — see below), and the `web.config` file from the repository; all four are required for the app to run under supervision.

Copy the `dist` folder, the `generated` folder, the `watchdog` folder, and `web.config` to `C:\Program Files\iisnode\www\clouddb`. These go in the root `clouddb` folder — `watchdog` sits alongside `dist`, not inside it.

### Configuring `config.json`

Create (or copy from the repo) a `config.json` file in the root `clouddb` folder. It's easier to edit this on your desktop first and move it back, since editing directly inside Program Files can be unreliable. A minimal MySQL setup looks like:

```jsonc
{
  "UseMySQL": true,

  "MySQL": {
    "Host": "127.0.0.1",
    "Port": 3306,
    "User": "sqlusername",
    "Password": "sqlpassword",
    "Database": "clouddb",
    "ConnectionLimit": 50
  },

  "Auth": {
    "AllowClusterRegistration": true,
    "RegisterClusters": [
      { "ClusterId": "yourClusterID", "Secret": "yourSecret" }
    ]
  }
}
```

If you'd rather use SQLite, set `"UseMySQL": false` and configure the `SQLite` block instead (see the `config.json` schema in the main repo's `CLAUDE.md`/README for the full set of fields and their defaults). A missing `config.json` falls back to SQLite with default settings, so a solo/self-test setup can technically run with no config file at all — but a cluster deployment should always explicitly set connection details.

**Note:** `ConnectionLimit` must be set explicitly in `config.json` if you're on MySQL/MariaDB — it does not fall back to a sensible default if omitted, and older `.env`-based setups that had this in the connection string will need it moved here.

### Launching via the Watchdog

Rather than launching the app directly, use the watchdog script to supervise it — this gives you automatic restart on crash or hang (see the Watchdog section below for full detail on how it works).

Edit `watchdog\watchdog-config.json` to confirm `appDir` points at your `dist` folder and `healthUrl` matches the port set in `config.json`'s `Server.Port` (default `http://localhost:3000/health`).

Make a blank `.bat` file to start the application under supervision, with the following contents, and save it somewhere **not** in Program Files:

```
@echo off
cd /d "C:\Program Files\iisnode\www\clouddb\watchdog"
node watchdog.js
pause
```
Double-click the `.bat` file — this launches the watchdog, which in turn spawns and monitors the app. You'll see both the app's normal boot logs and the watchdog's own status lines in the same window.

## Watchdog / Crash Recovery

Rather than launching the app directly, this project uses a small Node.js watchdog script to supervise it. The watchdog spawns the app as a child process, monitors it for both hard crashes and hangs, and automatically restarts it when needed — without requiring any interaction from you.

### How it works

- **Crash detection**: if the app's Node process exits for any reason (crash, forced kill, unhandled fatal error), the watchdog detects the exit immediately and relaunches it.
- **Hang detection**: the watchdog also periodically calls the app's `GET /health` endpoint. This route performs a real, lightweight database round-trip (not just a "the process is alive" check), so a hung process, a lost DB connection, or a deadlocked internal state all get caught the same way a hard crash would.
- **Backoff between restarts**: to avoid hammering a broken deploy with rapid restart attempts, each restart waits progressively longer than the last (starting at 1 second, doubling each time, capped at 30 seconds by default). If the app stays up and healthy for a sustained period (2 minutes by default), the backoff resets back to the starting delay — so a one-off blip doesn't slow down future recovery.
- **Crash-window limit**: if the app crashes too many times in too short a window (default: more than 5 crashes within 5 minutes), the watchdog stops trying to auto-restart and logs clearly that manual intervention is needed. This prevents an infinite restart loop against something like a bad `config.json` or a broken build. The watchdog process itself stays running and keeps logging in this state — it just stops relaunching the app until you fix the underlying issue and restart the watchdog yourself.
- **Single-window output**: the app's own logs (Nest bootstrap, inventory activity, etc.) are piped into the watchdog's console window rather than opening a second window — you get one window showing both the app's logs and the watchdog's own status lines (crash detection, restart timing, health check results).
- **Persistent log file**: everything the watchdog logs to its console is also written to `watchdog\watchdog.log`, so you can review restart history even if you weren't watching the console at the time.

### Configuration

All watchdog behavior is controlled by `watchdog\watchdog-config.json` — no code changes are needed to retune timing or thresholds:

```jsonc
{
  "appDir": "C:\\Program Files\\iisnode\\www\\clouddb\\dist",
  "appEntry": "main.js",
  "healthUrl": "http://localhost:3000/health",
  "healthIntervalMs": 20000,
  "healthTimeoutMs": 5000,
  "startupGraceMs": 15000,
  "backoffStartMs": 1000,
  "backoffMaxMs": 30000,
  "backoffMultiplier": 2,
  "crashWindowMs": 300000,
  "maxCrashesInWindow": 5,
  "healthyResetMs": 120000,
  "logFile": "watchdog.log"
}
```

Confirm `appDir` matches your actual `dist` folder location, and that the port in `healthUrl` matches `Server.Port` in `config.json` (default 3000). The rest of the values are reasonable defaults and don't need to be changed for typical use, but can be tuned if you find restarts happening too eagerly or too slowly for your setup.

### Auto-starting the watchdog at boot/login

Since the watchdog itself needs to be running for any of this to work, set it up to auto-start via Task Scheduler so it comes back up automatically after a reboot, without you needing to remember to double-click the bat file.

1. Open **Task Scheduler** (search Start menu, or `taskschd.msc` in Run).
2. In the right-hand panel, click **Create Task...** (not "Create Basic Task").
3. **General tab:**
   - Name: `ArkCloudStorage Watchdog`
   - Check **"Run whether user is logged on or not"** if you want it independent of a login session (requires storing a password once); otherwise leave the default ("Run only when user is logged on") if this is a solo/dev machine and a login-dependent start is fine
   - Check **"Run with highest privileges"** — recommended given the IISNode/IIS interactions and file access under `Program Files`
4. **Triggers tab → New...:**
   - Begin the task: **At log on** (or **At startup** if you enabled "run whether logged on or not" above)
   - Leave delay/repeat settings default unless you want a startup delay
5. **Actions tab → New...:**
   - Action: **Start a program**
   - Program/script: `node.exe` (use the full path, e.g. `C:\Program Files\nodejs\node.exe`, if plain `node` doesn't resolve under the Task Scheduler context — it often doesn't, even if it works fine from an interactive terminal)
   - Add arguments: `watchdog.js`
   - Start in: `C:\Program Files\iisnode\www\clouddb\watchdog`
6. **Conditions tab:**
   - Uncheck **"Start the task only if the computer is on AC power"** if this is a server/always-on machine
7. **Settings tab:**
   - Check **"If the task fails, restart every..."** (e.g. every 1 minute, with a restart attempt limit) — this gives the watchdog process itself an outer layer of crash recovery, one level above the app-level recovery it already provides
   - Uncheck (or set a very large value for) **"Stop the task if it runs longer than..."**, since this task is meant to run indefinitely

Save, then test it once manually (right-click the task → **Run**) before relying on a reboot to confirm it, since scheduled tasks don't always inherit the same PATH/environment as an interactive shell — this is the most common point of failure.

## Task Scheduler Setup — Auto-start Watchdog

1. Open Task Scheduler (search Start menu, or taskschd.msc in Run).
2. In the right-hand panel, click Create Task... (not "Create Basic Task" — you want the full options this gives you).
### 3. General tab:
- Name: ArkCloudStorage Watchdog
- Check "Run whether user is logged on or not" if you want it independent of a login session (requires storing a password once); otherwise leave default ("Run only when user is logged on") if this is a solo/dev machine and you're fine with it depending on your session
- Check "Run with highest privileges" — recommended since IISNode/IIS interactions and file access under Program Files are involved
### 4. Triggers tab → New...:
- Begin the task: At log on (or At startup if you unchecked the login-dependency box above)
- Leave delay/repeat settings default unless you want a startup delay
### 5. Actions tab → New...:
- Action: Start a program
- Program/script: node.exe (or the full path, e.g. C:\Program Files\nodejs\node.exe, if node isn't on the system PATH for the scheduled-task context — it often isn't, even if it works fine in your interactive terminal)
- Add arguments: watchdog.js
- Start in: C:\Program Files\iisnode\www\clouddb\watchdog
### 6. Conditions tab:
- Uncheck "Start the task only if the computer is on AC power" if this is a server/always-on machine (relevant default that trips people up on desktop-class hardware)
### 7. Settings tab:
- Check "If the task fails, restart every..." and set something like 1 minute, with a restart attempt limit — this gives you an extra outer safety net in case the watchdog process itself ever dies, not just the app it's monitoring
- Uncheck "Stop the task if it runs longer than..." or set it to a very large value / disable it — by design this task should run indefinitely

Save, then test it once manually (right-click the task → Run) before rebooting, to confirm the paths and node.exe resolution work correctly in the Task Scheduler context — that's the most common failure point, since scheduled tasks don't always inherit the same PATH/environment as an interactive shell.

## Testing

Install the mod onto your server with the GameUserSettings.ini information matching what you set in `config.json`. Launch the app via the watchdog's `.bat` file (see "Launching via the Watchdog" above) and watch the terminal window — it should show the app's boot sequence, followed by the watchdog's own health-check confirmation once it comes up. Start the ARK server and confirm it finds the localhost address and connects. Place a few dedis in-world and load the same resource item into both. If the connection to the database is working, you should see the total amount replicate across both. You can validate this by watching the same terminal window for the resource transaction log, and checking the database table for the resource entry. If nothing looks off, enjoy your shiny new network-connected dedis :)

---

## Should you ever need to recompile the app for whatever reason...

Since IISNode cannot run TypeScript directly, it needs to be compiled to `.js` first. You'll also need the Prisma-generated client output for whichever database(s) you're using. Before doing any of this, Node.js needs to be installed -> https://nodejs.org/en/download.

Extract the source files (excluding the `dist` folder) somewhere outside Program Files.

Open an administrative command prompt, `cd` into wherever you extracted the source, and run:

```
npm install
npm run prisma:generate
npm run build
```

- `npm run prisma:generate` generates **both** Prisma clients (`schema.mysql.prisma` and `schema.sqlite.prisma`) in one step — this project uses two separate schema files rather than a single `schema.prisma`, so a plain `npx prisma generate` won't pick up either one on its own. If you only need one backend, you can instead run `npm run prisma:generate:mysql` or `npm run prisma:generate:sqlite` individually.
- `npm run build` (`nest build`) compiles the TypeScript and wipes any stale `dist/` output first. If you'd rather do it manually:

Remove-Item -Recurse -Force .\dist
npx tsc -p tsconfig.build.json

Once built, copy the resulting `dist` folder — along with the `generated` folder produced by the Prisma generate step — into your `clouddb` folder in the IISNode directory, replacing what's there. The `watchdog` folder does not need to be replaced during a recompile, since it's plain JS and untouched by the build — only redeploy it if you've changed the watchdog script or config itself.

**Important:** `web.config`'s handler path must point to `dist/main.js`, not `dist/src/main.js` — this was a common misconfiguration in earlier versions of this guide.

It should go without saying: if the app is currently running under the watchdog, close the watchdog's window first (this stops both the watchdog and the app cleanly) before copying new files into the IISNode folder — closing only the app's window while leaving the watchdog running would just trigger an immediate, unwanted restart against the old build.

Open an administrative command prompt and run `iisreset /restart` to restart the IIS service and reload everything.

Then double-click the watchdog's `.bat` file again to relaunch the app under supervision.
