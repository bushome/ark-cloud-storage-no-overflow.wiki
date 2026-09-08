``` _         _         _                           _          _ 
   / \   _ __| | __    / \   ___  ___ ___ _ __   __| | ___  __| |
  / _ \ | '__| |/ /   / _ \ / __|/ __/ _ \ '_ \ / _` |/ _ \/ _` |
 / ___ \| |  |   <   / ___ \\__ \ (_|  __/ | | | (_| |  __/ (_| |
/_/__ \_\_|  |_|\_\ /_/   \_\___/\___\___|_| |_|\__,_|\___|\__,_|
/ ___|  __ ___   _____     / \   _ __ ___| |__ (_)_   _____ _ __ 
\___ \ / _` \ \ / / _ \   / _ \ | '__/ __| '_ \| \ \ / / _ \ '__|
 ___) | (_| |\ V /  __/  / ___ \| | | (__| | | | |\ V /  __/ |   
|____/ \__,_| \_/ \___| /_/   \_\_|  \___|_| |_|_| \_/ \___|_|   
```

A separate tool with nothing to do with your cloud storage but works parallel to the SQLite's database archiving functionality. Your
dedicated storage box contents are already safe in the database once the app is running — this instead protects ARK's own save
file (your world, your character, your tamed creatures), which still only exists in ARK's own save.
ARK's automatic saving is not reliable, so this tool watches your save folder and takes its own backup every time it actually
changes.

To use it, just double-click ArkSaveArchiver.cmd.

On first run it automatically finds your ARK install (Steam or Xbox/Microsoft Store) and starts watching it — nothing to
configure. Leave the window open in the background while you play; closing it stops the protection until you run it again.

If you want a backup taken right now instead of waiting for the next change — for example, right before installing a major ARK
update — double-click ArkSaveArchiver-SnapshotNow.cmd instead. This takes one backup immediately and closes on its own, without
needing to leave a window open.

Backups are saved as compressed .zip files in an "archives" folder next to the script. It automatically keeps the last 10 per
watched item and deletes older ones on its own, the same way the sqlite application works for cloud storage.

NOTE: If it can't find your ARK install automatically, it will ask you to type the folder path yourself once. Whether found
automatically or typed in, this only needs to happen once — it's remembered in a config file next to the script for every
run after that.

You can find this tool in a zip listing among the releases on the main repo page. https://github.com/bushome/ark-cloud-storage-no-overflow/releases