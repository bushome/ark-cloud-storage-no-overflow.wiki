```
                    /$$$$$$ /$$$$$$  /$$$$$$  /$$   /$$                 /$$          
       _.-;;-._    |_  $$_/|_  $$_/ /$$__  $$| $$$ | $$                | $$ 
'-..-'|   ||   |     | $$    | $$  | $$  \__/| $$$$| $$  /$$$$$$   /$$$$$$$  /$$$$$$
'-..-'|_.-;;-._|     | $$    | $$  |  $$$$$$ | $$ $$ $$ /$$__  $$ /$$__  $$ /$$__  $$
'-..-'|   ||   |     | $$    | $$   \____  $$| $$  $$$$| $$  \ $$| $$  | $$| $$$$$$$$
'-..-'|_.-''-._|     | $$    | $$   /$$  \ $$| $$\  $$$| $$  | $$| $$  | $$| $$_____/
                    /$$$$$$ /$$$$$$|  $$$$$$/| $$ \  $$|  $$$$$$/|  $$$$$$$|  $$$$$$$
                   |______/|______/ \______/ |__/  \__/ \______/  \_______/ \_______/
```
## Setup of Internet Information Services

If you are running a private cluster and have Internet Information Services already installed on your private host, you can run the Node.js app under that framework.

- Install IIS Service under the add/remove Windows components
- Install the iisnode module for IIS -> https://github.com/Azure/iisnode, once installed, open the IIS Services manager and look under modules. You should see iisnode there. Close the IIS Manager....just a validation check to make sure the thing installed.
- Install URL Rewrite <https://www.iis.net/downloads/microsoft/url-rewrite>, Open IIS Manager, Select the server node (top of the tree), Double-click Feature Delegation, Set Handler Mappings to Read/Write, Close IIS Manager, Open an administrative powershell window and punch in, `Enable-WindowsOptionalFeature -Online -NoRestart -FeatureName IIS-Websockets`. Re-open the IIS Manager -> Modules -> and check to make sure the websockets module installed. That's it, close IIS manager.

Now navigate to `C:\Program Files\iisnode\www\` and make a folder called `clouddb` there. This is where the Node.js application will be executed from.

## Setup of MariaDB SQL Engine

Install and setup MariaDB SQL Engine -> https://mariadb.org/download/. If you need a video reference for setting up MariaDB -> https://www.youtube.com/watch?v=dHhoCvDVQP0

Once installed, open the HeidiSQL client, connect to your local instance using the root password you made during setup, create a `utf8mb4_general_ci` database and name it `clouddb`.

You will want to grab the `migration.sql` file from the repository under `prisma\migrations\20241018184046_initial\migration.sql`. When you double click it, it will open up the query in Heidi. Before you go about executing it, **you need to have the clouddb database selected before executing the query**, otherwise it will stick the tables under the wrong database. Once the tables are created you can close Heidi.

## Deploying the Node.js Application — Quick Path (Deployables/NodeJS)

The fastest way to get running: the repository ships a precompiled, ready-to-run copy of the app at `Deployables/NodeJS/` in the repo. This skips the build step entirely.

1. Clone or download the repository.
2. Copy the entire contents of `Deployables/NodeJS/` to `C:\Program Files\iisnode\www\clouddb`. You should end up with `dist\`, `generated\`, `watchdog\`, `config.json`, `package.json`, `package-lock.json`, and `web.config` sitting directly in `clouddb`.
3. Open an administrative command prompt in `C:\Program Files\iisnode\www\clouddb` and run:
   ```
   npm install
   ```
   This pulls in the runtime dependencies (Node.js itself must already be installed — see the recompile section below if you need it).
4. Edit `config.json` (see the **Configuration** section below) with your MariaDB credentials and cluster ID/secret.
5. Set up the launch bat file and watchdog as described under **Running the Application** below.

If you'd rather build from source instead of using the precompiled `Deployables/NodeJS/` folder, skip to **Should you ever need to recompile the app**.

## Configuration

**This project does not use a `.env` file.** All configuration lives in a single `config.json` file, which must sit in the root of the deployed app — directly inside `clouddb`, alongside `dist\`, `generated\`, and `watchdog\`. It does **not** go inside the `dist` folder; if it's placed there, it will be silently deleted the next time the app is rebuilt, since rebuilding wipes `dist\` first.

A minimal `config.json` for a MariaDB-backed cluster deployment looks like this:

```json
{
  "UseMySQL": true,
  "MySQL": {
    "Host": "localhost",
    "Port": 3306,
    "Database": "clouddb",
    "User": "yoursqlusername",
    "Password": "yoursqlpassword",
    "ConnectionLimit": 50
  },
  "Auth": {
    "RegisterClusters": [
      { "ClusterId": "yourclusterid", "Secret": "yoursecret" }
    ]
  },
  "Server": {
    "Port": 3000
  }
}
```

Notes:
- `MySQL.ConnectionLimit` must be set explicitly — it does **not** fall back to a sensible default if omitted.
- `Auth.RegisterClusters` takes an array, so multiple cluster ID/secret pairs can be bootstrapped at once if you're running more than one cluster through the same API instance.
- Every field has a built-in default if you leave it out entirely — an empty or missing `config.json` boots with SQLite in a zero-config solo-player mode. For a real cluster deployment, at minimum set `UseMySQL`, `MySQL.*`, and `Auth.RegisterClusters` as shown above.
- Fields not shown here (`Inventory.BatchWindowMs`, `AuditLog.RetentionDays`, `AuditLog.DiscordWebhook`, `Logging.Verbose`) all have working defaults and only need setting if you want to change them from default behavior.

## Running the Application

Copy `web.config` into the root `clouddb` folder if it isn't already there (it ships as part of `Deployables/NodeJS/`, or comes from the repo root if building from source).

Make a blank `.bat` file to start the application. Save it somewhere **not** in Program Files:

```
@echo off
cd /d "C:\Program Files\iisnode\www\clouddb\dist"
node main.js
pause
```

Double-click the bat file and the application will start running.

**Optional but recommended — the watchdog.** A `watchdog\` folder ships alongside the app and can supervise the Node.js process, automatically restarting it if it crashes. Open `watchdog\watchdog-config.json` and set `appDir` to your deployment's actual `dist` path (e.g. `C:\\Program Files\\iisnode\\www\\clouddb\\dist`). Then launch via the watchdog instead of the plain bat file:

```
@echo off
cd /d "C:\Program Files\iisnode\www\clouddb\watchdog"
node watchdog.js
pause
```

Note: closing the watchdog's console window is **not** the same as a clean stop — the watchdog may interpret it as a crash and auto-relaunch the app before you can act. If you need to intentionally stop the app without it restarting, close the watchdog process itself first.

## Testing

Install the mod onto your server with the GameUserSettings.ini information matching your `config.json`'s port and cluster credentials. Start the server and watch the terminal window — it should find the API at the configured address and connect. Place a few dedicated storage boxes in-world and load the same resource item into both. If the connection to the database is working you should see the total amount replicate across them. You can validate the communication by looking at the API terminal window for the resource transaction log, and in the database table for the resource entry. If nothing looks out of place, enjoy your shiny new network-connected dedis :)

---

## Should you ever need to recompile the app for whatever reason...

Only needed if you're building from source rather than using the precompiled `Deployables/NodeJS/` folder — for example, if you've made code changes of your own.

Since IISNode cannot run TypeScript, it needs to be compiled into `.js` first. Node.js itself needs to be installed on whichever machine does the building: https://nodejs.org/en/download

Extract the source files (the full repo, `src\`, `prisma\`, `package.json`, etc.) somewhere outside Program Files. Open an administrative command prompt there and run:

```
npm install
npm run prisma:generate
npm run build
```

`npm run prisma:generate` generates **both** Prisma clients this project needs (`generated\mysql-client` for MariaDB/MySQL and `generated\sqlite-client` for the SQLite path) from the two schema files already committed in `prisma\`. `npm run build` compiles the TypeScript into `dist\`.

Once built, you'll need to bring these to your `clouddb` deployment folder:
- `dist\` (the compiled app)
- `generated\` (the Prisma client output — required at runtime, the app will fail on its first database call without it)
- `config.json` (create fresh, or reuse your existing one — see **Configuration** above)
- `web.config`
- `watchdog\` (optional, if using it)
- `package.json` and `package-lock.json`, followed by `npm install` run inside `clouddb` itself to pull in runtime dependencies

Copy these in deliberately, file by file or folder by folder — **do not** copy the whole extracted source tree over the top of your `clouddb` deployment folder, since that risks pulling in test-only settings or overwriting your live `config.json`.

It should go without saying that if you had the application running, close it before copying new files into the folder.

Open an administrative command prompt and run `iisreset /restart` to restart the IIS service, then relaunch the app via your bat file or watchdog as before.

## Recovering a lost or new character

If a player loses their character and needs their old storage relinked
to a new one, `clouddb-remap-player` handles this regardless of how
you're running the API — it connects directly to your database, not to
the API process. See the [Recovering a Lost or New Character
page](https://github.com/bushome/ark-cloud-storage-no-overflow/wiki/Recovering%E2%80%90a%E2%80%90Lost%E2%80%90or%E2%80%90New%E2%80%90Character) for full usage. It ships as
both a Windows executable and a native Linux binary, so if your API runs
on Linux/Unix or in a container, you can run the Linux binary directly on
that same host.
