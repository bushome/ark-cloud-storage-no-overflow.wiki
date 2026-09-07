```

 /$$$$$$$                    /$$       /$$           /$$                          
| $$__  $$                  | $$      |__/          | $$                             ______
| $$  \ $$  /$$$$$$         | $$       /$$ /$$$$$$$ | $$   /$$  /$$$$$$   /$$$$$$   |_,.,--\ 
| $$$$$$$/ /$$__  $$ /$$$$$$| $$      | $$| $$__  $$| $$  /$$/ /$$__  $$ /$$__  $$     ||
| $$__  $$| $$$$$$$$|______/| $$      | $$| $$  \ $$| $$$$$$/ | $$$$$$$$| $$  \__/     ||
| $$  \ $$| $$_____/        | $$      | $$| $$  | $$| $$_  $$ | $$_____/| $$           ##
| $$  | $$|  $$$$$$$        | $$$$$$$$| $$| $$  | $$| $$ \  $$|  $$$$$$$| $$           ##
|__/  |__/ \_______/        |________/|__/|__/  |__/|__/  \__/ \_______/|__/      

```

# Recovering a Lost or New Character (clouddb-remap-player)

`clouddb-remap-player.exe` is a standalone recovery tool, separate from
the main API process. It connects directly to your database — SQLite or
MySQL/MariaDB — so **it works no matter how you're running the API
itself**: the SEA exe, the Go-launcher, plain `node dist/main.js` under
IISNode, or Docker. It doesn't matter which deployment target you're
using, only which database backend that deployment points at.

**Ships for both Windows and Linux.** If your API is hosted on Linux/
Unix or inside a Docker container, run the native Linux binary directly
on that same host — no need for a separate Windows machine. Both
binaries build from identical source (the drivers used are pure Go with
no `cgo` on either platform), so there's no behavior difference between
them.

**On Linux, mark the binary executable before running it the first
time:**
```bash
chmod +x clouddb-remap-player
```
The binary ships zipped alongside the Windows exe, and zip archives
don't reliably preserve the Unix executable bit on extraction. This is a
one-time step, not a sign anything is wrong with the download.

## Why you'd need this

`dedicatedStorage.ownerId` is keyed on the player's Unreal Engine
`PlayerId`. If a player loses their character and is forced to make a
new one, their old `PlayerId` no longer matches — and since storage is
tied to `PlayerId`, their previously stored resources become permanently
unreachable under the new character. This tool relinks the old storage
data to the new `PlayerId`.

## Usage

1. Run the tool (`clouddb-remap-player.exe` on Windows, or the compiled
   `clouddb-remap-player` binary on Linux). It asks which database you're
   using — SQLite or MySQL/MariaDB (or pass `-db path/to/cloudstorage.db`
   / `-mysql` on the command line to skip that prompt).
2. **For SQLite**: point it at your `cloudstorage.db` file (it can also
   find it automatically if run from the same folder as the launcher).
   **For MySQL/MariaDB**: enter your host, port, user, password, and
   database name when prompted.
3. It lists the `PlayerId`s it already has stored data for (with row
   counts), so you can identify the affected player's old ID without
   already having it written down.
4. Get the new `PlayerId` in-game via the `showmyadminmanager` console
   command — it's listed next to the character name.
5. Provide both IDs. Rows that collide on the same `(clusterId,
   resourceId)` under the new ID have their amounts **summed**, not
   overwritten — the expected outcome for a player recovering access on
   a server they were already active on, not an edge case.

Once relinked, the resources become available again the next time that
player places storage boxes and opens them to sync.

## Remembering your connection details

**On first successful connection, it offers to save your connection
details** to a file named `remap-player-credentials.json` next to the
exe, so you won't need to re-enter them on future runs — the database
path for SQLite, or the full connection details for MySQL. Delete that
file any time you want to be asked again (for example, after rotating a
database password). There's no separate "update credentials" flow —
deleting the file and re-running is the whole reset story.

Pass `-no-save` to skip the save prompt for a single run without
deleting anything already saved.

## Backups — different by backend

**SQLite**: an unconditional plain file copy of the database is made
before any change, no flag to skip it. This is a genuine one-click
restore — just swap the backup file back in if something looks wrong.

**MySQL/MariaDB**: there's no single file to copy for a networked
database. Instead, the tool dumps the entire `DedicatedStorage` table as
a plain `.sql` script (`INSERT ... ON DUPLICATE KEY UPDATE`, so replaying
it restores original amounts even if a row still exists) before making
any change. This is a safety net for manual recovery via any MySQL
client — not a one-click restore the way the SQLite backup file is,
worth knowing before relying on it.

## Command-line flags (for scripted/non-interactive use)

```
clouddb-remap-player.exe                                    (fully interactive)
clouddb-remap-player.exe -db path\to\cloudstorage.db
clouddb-remap-player.exe -db path\to\cloudstorage.db -old 123456 -new 789012
clouddb-remap-player.exe -mysql
clouddb-remap-player.exe -mysql -host db.example.com -port 3306 -user root -password secret -database clouddb
```

Any flag you provide skips the corresponding prompt; anything you leave
out falls back to a saved value (if present) or an interactive prompt.
