The very first requirement you will need to do is have the original source files for the gateway as all other packages rely on that for compiling. You will need a parent folder to contain 

## Directory Structure (`src/`)

```
auth/
  controller/auth.controller.ts      POST /auth/login, /auth/register (both @AllowUnauthorized)
  service/auth.service.ts            cluster register/login, config.json Auth.RegisterClusters bootstrap
  guard/auth.guard.ts                global guard, reads x-cluster-id/x-cluster-secret (HTTP headers or WS upgradeHeaders)
  decorator/cluster-id.decorator.ts  @ClusterId() param decorator
  decorator/allow-unauthorized.decorator.ts
  util/cluster-context.ts            setClusterId/getClusterId — stores clusterId on the WS client.data or HTTP request object
  dto/                               cluster.dto, login.request.dto, register.request.dto
config/
  config.loader.ts                    loadConfig() — reads and validates config.json (see Key Patterns note on path resolution)
  app-root.ts                         getAppRootDir()/resolveAppPath() — anchors config.json lookup to app root, not cwd
  dto/app-config.dto.ts               AppConfigDto and nested config DTOs, with per-field defaults
database/
  service/database.service.ts        DatabaseService — Proxy-based, NOT `extends PrismaClient`.
                                     Builds either a PrismaMariaDb or PrismaLibSQL adapter
                                     at startup based on config.json's UseMySQL flag, wraps
                                     whichever concrete generated client (mysql-client or
                                     sqlite-client) results, and forwards all Prisma-surface
                                     calls (model delegates, $transaction, $connect, etc.)
                                     through a Proxy `get` trap. Declaration-merged with
                                     MySqlPrismaClient's interface for type-checking at
                                     existing call sites. SQLite boot-time integrity check
                                     (ensureSqliteResilience) runs in onModuleInit(), before
                                     $connect() — see SqliteResilienceService section.
  database.module.ts                 providers: DatabaseService, SqliteResilienceService
  service/sqlite-resilience.service.ts  @Cron('*/15 * * * *') periodic backup job — no-ops under MySQL
  util/sqlite-resilience.util.ts     resolveSqliteFsPath, ensureSqliteResilience (boot-time
                                     quick_check + WAL setup + restore), createBackupIfNeeded
                                     (VACUUM INTO via Prisma's own connection)
inventory/
  service/inventory.service.ts       core logic: per-key locking, batching, deduction, audit logging
  gateway/inventory.gateway.ts       WS gateway at path "/inventory": subscribe/unsubscribe/update messages
  controller/inventory.controller.ts GET/POST /inventory (HTTP alternative to WS)
  service/dupe-detection.service.ts  @Cron jobs: burst detection (5 min) + audit log pruning (daily 3am)
  dto/storage.dto.ts                 abstract base (type, ownerId)
  dto/dedicated-storage.dto.ts       extends StorageDto<"dedicated">, adds resourceId/amount
lib/
  custom-ws-adapter.service.ts       WsAdapter subclass that stashes request.headers onto ws.upgradeHeaders on connect
constants.ts                         env/metadata key string constants
app.module.ts
main.ts                              bootstrap: cors, custom WS adapter, global ValidationPipe, global AuthGuard
```
Type augmentation files (`express.d.ts`, `ws.d.ts`) extend `Request`/`WebSocket`
with `clusterId`/`data.clusterId`.

## Watchdog (project root, outside `src/`)
```
watchdog/
 watchdog.js                         standalone Node.js supervisor script
 watchdog-config.json                spawn target, health endpoint, backoff/crash-window config
```
Lives at the project root, not under `src/` — it's plain JS, not TypeScript, and
isn't compiled by `nest build`/`tsc`. Deployed by copying the folder as-is
alongside `dist/`, `generated/`, and `config.json`.

`watchdog-config.json`'s `appDir` is an **absolute, environment-specific path** —
each real deployment (`clouddb`, `clouddbSEA`, `Deployables/NodeJS`
install) needs its own value pointed at wherever that copy's `dist/` actually
lives.