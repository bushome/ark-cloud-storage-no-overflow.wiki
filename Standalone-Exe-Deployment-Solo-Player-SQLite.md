```
  /$$$$$$   /$$$$$$  /$$       /$$   /$$                     /$$$$$$$$ /$$   /$$ /$$$$$$$$
 /$$__  $$ /$$__  $$| $$      |__/  | $$                    | $$_____/| $$  / $$| $$_____/
| $$  \__/| $$  \ $$| $$       /$$ /$$$$$$    /$$$$$$       | $$      |  $$/ $$/| $$      
|  $$$$$$ | $$  | $$| $$      | $$|_  $$_/   /$$__  $$      | $$$$$    \  $$$$/ | $$$$$   
 \____  $$| $$  | $$| $$      | $$  | $$    | $$$$$$$$      | $$__/     >$$  $$ | $$__/   
 /$$  \ $$| $$/$$ $$| $$      | $$  | $$ /$$| $$_____/      | $$       /$$/\  $$| $$      
|  $$$$$$/|  $$$$$$/| $$$$$$$$| $$  |  $$$$/|  $$$$$$$      | $$$$$$$$| $$  \ $$| $$$$$$$$
 \______/  \____ $$$|________/|__/   \___/   \_______/      |________/|__/  |__/|________/
                \__/                                                                      
```
This page covers the self-extracting Windows launcher for solo/single-
player use — a portable Go-based stub that embeds a Node.js runtime and
this project's SQLite-backed build, so a single-player ARK user can get
cloud storage running with no separate installs, no database to set up,
and minimal configuration.

**Status: built and verified end-to-end.** Cold-extraction tested into an
arbitrary folder, confirmed clean boot, confirmed reachable by a real ARK
client over WebSocket, confirmed real gameplay inventory writes, and
confirmed a crafting-station stress test (7 stations, standard
methodology) landing at exactly the expected amount with zero overage
under real gameplay load.

## Who this is for

Solo/single-player ARK users who want cloud storage for their own saves
without running a MySQL/MariaDB server or installing Node.js themselves.
Download one file, run it, paste a few lines into your game settings.

**Not for cluster/multi-server operators** — this target has no MySQL
capability at all (it's genuinely SQLite-only, not MySQL-with-a-fallback).
If you're running a server cluster, see the [Standalone Executable
(Cluster Operator, MySQL) page](Standalone Exe Deployment Cluster Operator MySQL)
instead.

## Platform requirements

**Windows PC only.** This does not work on PlayStation or Xbox
console — console players have no file-system access, no
`GameUserSettings.ini` to edit, and no way to install a companion app.
Console storage boxes only work in a server/client context where someone
else is hosting the cluster; solo self-hosting via this tool isn't
possible on console at the config-entry step, before file access even
becomes relevant.

**Xbox app on PC works fine** — this limitation is specifically about
console hardware, not the Xbox/GDK build in general.

## Installation

Copy the folder to wherever you want this application to live — **other
than a protected directory like Program Files**. Windows' permission
restrictions on those folders can interfere with the app extracting and
writing its own files.

## Getting started

1. Run `clouddbgo-launcher.exe`. Accept any firewall prompt you get —
   this is standard Windows behavior for an app that listens for
   incoming connections (the mod connects to it over WebSocket).
   On first run it:
   - Extracts its embedded Node.js runtime and app files next to itself
   - Generates a `config.json` with a random `ClusterId`/`Secret` if one
     doesn't already exist
   - Sets up its local SQLite database automatically — nothing else to
     configure
   - Prints a ready-to-paste `[CloudStorage]` block to the console
2. Copy that block into your `GameUserSettings.ini`:
   ```
   [CloudStorage]
   ID=<ClusterId>
   Secret=<Secret>
   URL="ws://127.0.0.1:<port>"
   ```
   (Port defaults to `3000` unless you've changed `Server.Port` in
   `config.json`.) The file lives at:
   - **Xbox/MS Store**:
     `\XboxGames\ARK- Survival Ascended\Content\ShooterGame\Saved\Config\WinGDK`
   - **Steam**:
     `\SteamLibrary\steamapps\common\ARK Survival Ascended\ShooterGame\Saved\Config\Windows`
3. Launch ARK. The mod connects automatically — no server restart needed.

**This block prints on every launch, not just the first one** — if you
ever need to find your `ClusterId`/`Secret` again (after reinstalling
ARK, verifying game files, or moving to a new PC), just run the launcher
again and copy it from the console output. Most players will never need
to open `config.json` directly.

**Do not manually delete or edit the `ClusterId`/`Secret` fields in
`config.json` once they're set.** Doing so generates a brand-new pair on
next launch and disconnects you from every storage box you've already
placed — there's no way to recover the old pair once it's gone.

## Where things live

Everything sits next to the launcher exe, matching this project's
convention across every deployment target:
- `config.json` — your cluster credentials and settings
- The extracted app + portable Node runtime
- Your SQLite database file
- `launcher.log` — mirrors console output, useful if something goes wrong
  and the window closed before you could read it

**Re-extraction is automatic when needed.** The launcher checks a version
marker and also spot-checks that the files it extracted are still
actually present — so if you move files around by hand or something goes
missing, it re-extracts automatically rather than failing with a
confusing error.

## Recovering after a lost or new character

If you ever lose your character and are forced to make a new one, your
old character's `PlayerId` no longer matches your new one — and since
storage is tied to `PlayerId`, your previously stored resources become
unreachable under the new character.

`clouddb-remap-player.exe` (bundled alongside the launcher) fixes this.
It now supports both SQLite and MySQL/MariaDB — for this solo-player
target you'll just pick SQLite when it asks (or it'll find your database
automatically if you're running it from the same folder as the
launcher):

1. Run it. It first lists the `PlayerId`s it already has stored data for
   (with row counts), so you can identify your old one without needing
   to already have it written down.
2. Get your new character's `PlayerId` in-game via the
   `showmyadminmanager` console command — it's listed next to your
   character name.
3. Provide both IDs to the tool to relink your old resources to your new
   character.

Once relinked, your previously stored resources become available again
the next time you place storage boxes and open them to sync.

**On first successful run, it offers to remember your database location**
in a file named `remap-player-credentials.json` next to itself, so you
won't be asked again on future runs. Delete that file any time you want
to be asked again.

## Data safety — automatic backups

Your SQLite database is protected automatically, with no configuration
needed:
- **WAL mode** enabled by default — more resilient to a crash mid-write
  than SQLite's default journal mode
- **Integrity check on every boot**, before the app starts serving
  requests
- **Automatic backup every 15 minutes**, keeping the last 6 snapshots
- **Automatic restore on detected corruption** — if corruption is ever
  found, the most recent valid backup is restored automatically. No
  player action required, and there are no files to manually copy or
  swap.

## Closing the app

Closing the window (the X button) stops everything immediately, no
confirmation needed — this is treated as an intentional shutdown.

## Known limitations

- **Windows PC only** — see Platform requirements above.
- **No MySQL support** — this target never touches MySQL at any point in
  its build. The generated `config.json` won't include a `UseMySQL`
  toggle, since presenting one here would be misleading.
- **Duplication race condition** — the same known ARK engine-level race
  described on the MySQL/cluster-operator page applies here too, and is
  mitigated the same way (an atomic deduction gate, verified to behave
  identically on this target's SQLite backend as it does on MySQL). This
  is most relevant if you run more than one crafting station against the
  same storage box concurrently, even solo — the race only requires
  concurrent structures, not multiple players.
- **This does not back up your ARK world save itself** — only this
  project's own cloud-storage database. ARK's own world-save data (bases,
  tamed creatures, everything else the game tracks) is not covered by
  this tool. Worth knowing: ARK's own autosave has been confirmed
  unreliable in practice — manual in-game saves and a clean game exit are
  the dependable ways your world state actually gets written to disk.
