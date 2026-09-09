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
# Native Deployment on Windows 11 via Internet Information Services and IISNode Module

## Prerequisites

Node.js — match the version used elsewhere in this project's actual deployments (24.x); confirm via `node --version`.

## Setup of Internet Information Services

If you are running a private cluster and have information internet services already installed on your private host then you can run the Node.JS app under that framework.

- Install IIS Service under the add/remove windows components
- Install the iisnode module for IIS -> <https://github.com/Azure/iisnode>, once installed, open the IIS Services manager and look under modules. You should see the iisnode there. Close the IIS Manager....just a validation check to make sure the thing installed.
- Install URL Rewrite <https://www.iis.net/downloads/microsoft/url-rewrite>, Open IIS Manager, Select the server node (top of the tree), Double-click Feature Delegation, Set Handler Mappings to Read/Write, Close IIS Manager, Open an administrativ powershell window and punch in, Enable-WindowsOptionalFeature -Online -NoRestart -FeatureName IIS-Websockets. Re-open the IIS Manager -> Modules -> and check to make sure the websockets module installed. That's it, close IIS manager.

Now navigate to C:\Program Files\iisnode\www\ and make a folder called clouddb there. This is where the node.js application will be executed from later.

## Setup of MariaDB SQL Engine

Install and setup MariaDB SQL Engine -> <https://mariadb.org/download/?t=mariadb&p=mariadb&r=12.3.3&os=windows&cpu=x86_64&pkg=msi&mirror=globotech>. If you need a video reference for setting up MariaDB-> <https://www.youtube.com/watch?v=dHhoCvDVQP0>

Once installed open the HeidiSQL client, connect to your local instance using the root password you made during setup, create a utf8mb4_general_ci database and name it clouddb.

You will want to grab the migration.sql file from the repository under prisma\migrations\20241018184046_initial\migration.sql. When you double click it, it will open up the query in Heidi. Before you go about executing it, YOU NEED TO HAVE THE CLOUDDB DATABASE SELECTED BEFORE EXECUTING THE QUERY otherwise it will stick it under the wrong database you intend on using. Now that the table is created to store the information from the dedi storages you can close Heidi.

**Note:** this manual migration.sql step is only needed for MySQL/MariaDB. If you'd rather run this project on SQLite instead (no external database server at all), skip this section entirely — see the config.json section below for the `UseMySQL: false` path.

## Deploying the Node.JS Application

You will find a "dist" folder located in the repository source files (or under `Deployables/NodeJS/`, which ships pre-built so you can skip the recompile section below entirely). That is a pre-compiled Node.js application that can be dropped in and ran, but you will need `config.json` — this project does **not** use a `.env` file — and the `web.config` file from the repository, and the `generated/` and `watchdog/` folders alongside `dist/`.

Copy `dist/`, `generated/`, `watchdog/`, `web.config`, `package.json`, and `package-lock.json` to `C:\Program Files\iisnode\www\clouddb`. Your final layout should look like:

```
clouddb/
├── dist/
├── generated/
├── watchdog/
├── config.json
├── package.json
├── package-lock.json
└── web.config
```

`node_modules/` also needs to exist here — run `npm install --production` from inside `clouddb` if you copied a pre-built `Deployables/NodeJS/` folder rather than building from source (it doesn't ship `node_modules/`).

Create `config.json` at the root of `clouddb` (as a sibling to `dist/`, not inside it) with your database credentials:

*config.json*

```json
{
  "UseMySQL": true,
  "MySQL": {
    "Host": "localhost",
    "Port": 3306,
    "User": "your-db-user",
    "Password": "your-db-password",
    "Database": "clouddb",
    "ConnectionLimit": 50
  },
  "Auth": {
    "RegisterClusters": [
      { "ClusterId": "your-cluster-id", "Secret": "your-cluster-secret" }
    ]
  }
}
```

`MySQL.User`/`Password`/`Database` are required if `UseMySQL: true` — there's no safe default, and the app will fail validation loudly on boot if any are missing. `Auth.RegisterClusters` is optional; leave it out entirely and register a cluster after first boot instead via `POST /auth/register`. `Server.Port`, `Inventory.BatchWindowMs`, `AuditLog.RetentionDays`, and `AuditLog.DiscordWebhook` are all optional too and fall back to sensible defaults.

To actually run the app with crash recovery, use the included watchdog rather than launching `node main.js` directly — a plain launch has no supervision at all, so if the process ever crashes it just stays down. Edit `watchdog/watchdog-config.json`'s `appDir` to point at `C:\Program Files\iisnode\www\clouddb\dist` (or the app root — see the watchdog's own docs for how `appDir`/`appEntry` relate), and make sure `isExe` is `false` or omitted.

Make a blank bat file so you can start the app under the watchdog, stick in the following and save it somewhere NOT in Program Files to execute:

```
@echo off
cd /d "C:\Program Files\iisnode\www\clouddb\watchdog"
node watchdog.js
pause
```

Double click the bat and the watchdog will launch the app and automatically relaunch it if it ever crashes.

**Note:** closing the bat's console window is not the same as a clean stop — the watchdog may treat that as a crash and try to relaunch the child before you can act. Stop the watchdog process itself first if you need an intentional shutdown.

## Testing

Install the mod onto your server with the GUS information matching the `ClusterId`/`Secret` you set (or registered via `/auth/register`) in `config.json`. Start the server and watch the terminal window, it should find the server at the localhost address and connect. Plop down a few dedis in world and load the same resource item in both. If it has a connection to the database you should see the total amount replicate across them both. You can validate the communication by looking at the api server window for the resource transaction log and in the database table for the resource entry. If there's nothing askew...enjoy your shiny new network connected dedis :)

---

## Should you ever need to recompile the app for whatever reason...

Since IISNode cannot run typescript it needs to be compiled into .js in order for IISNode to pick it up. Before you can do that, Node.JS needs to be installed — <https://nodejs.org/en/download> — matching the version noted in Prerequisites above. With that out of the way, extract the source files excluding the "dist" folder someplace that isn't in program files again.

Open a command prompt and `cd` into wherever you extracted the source to, then run:

```
npm install
npm run build
npm run prisma:generate
```

`npm install` pulls in everything the project needs, including `@nestjs/schedule` and the Prisma driver adapters (`@prisma/adapter-mariadb`, `@prisma/adapter-libsql`, `@libsql/client`) — nothing extra to install by hand. `npm run prisma:generate` generates **both** the MySQL and SQLite Prisma clients regardless of which one you actually run. Neither step needs a `.env` file or `DATABASE_URL` — this project doesn't use either.

Your compiled output will be in `dist/` — copy its contents into your `clouddb\dist` folder in the IISNode directory, replacing what's there.

It should go without saying that if you had the application open, you should close it (or stop the watchdog) before copying new files into the node's folder.....

Open an administrative command prompt and type `iisreset /restart`, this will restart the IIS service and get it all reloaded again for good measure.

Then just double click your bat file again to relaunch the app under the watchdog.

## An alternative to IISNode entirely

If you'd rather not deal with IISNode's crash-recovery behavior under a long-lived WebSocket connection at all, this project also ships a packaged standalone Windows executable (no Node.js install required on the host) — see the [Standalone Exe Deployment (Cluster Operator / MySQL)](https://github.com/bushome/ark-cloud-storage-no-overflow/wiki/Standalone-Exe-Deployment-Cluster-Operator-MySQL) page. This is what this project's own production cluster currently runs.
