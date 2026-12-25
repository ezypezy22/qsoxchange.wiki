# Your data and backups

## Your database

All your logs are in **one SQLite database file** (`.qsodb`), by default `Documents/QSOXchange/QSOXchange.qsodb`.

- Each contact is written to disk the moment it's logged.
- **Deleted contacts and deleted logs stay in the file, hidden**, so a mistaken delete can be recovered.
- You can have more than one database (one for a club or a DXpedition, say): **Log ▾ › New database…** and **Open database…**.
- Opening a log in a newer QSOXchange adds any new columns without changing its version, so an older QSOXchange can still open it.

Don't open the same database from two computers over a network share: use [Shared logging](Shared-Logging) instead. To log on a
laptop away from home and bring the contacts back, give the laptop a database of its own and see
[Field computers](Field-Computers): a copy of your main database won't pair.

## Backups

QSOXchange copies the whole database into a **Backups** folder beside it (or a folder you choose):

- when it's opened,
- every hour while it's open,
- when QSOXchange closes (its windows go at once, and the copy finishes out of sight: with a big log, QSOXchange can still be
  running for a few seconds),

each time only if it has changed. The newest **20** are kept.

**Settings › Backups** has **Back up now**, how many to keep, where, and the newest backup's time.

### Backups in the cloud

> **New in 26.12.38.**

**Settings › Backups › Backups in the cloud** sends each backup to your own **Microsoft OneDrive** or **Dropbox** as well, so a
copy is safe even if the computer is lost.

1. Click **Connect Microsoft OneDrive…** or **Connect Dropbox…**. Your browser opens the provider's own sign-in page.
2. Sign in and allow QSOXchange. The tab then says **QSOXchange is connected**, and Settings shows your account.

From then on, after each backup the newest is uploaded to QSOXchange's own folder in your account, under **Apps**, and the same
number is kept there as on your computer. Large databases go up in pieces. An upload that fails is tried again at the next hourly
check, and a backup made as QSOXchange closes goes up the next time it opens.

- **Upload now** sends the newest backup straight away.
- **Once a backup is in the cloud, keep only the newest on this computer**: for backing up to the cloud *instead of* locally.
  One copy always stays on the computer, so QSOXchange can tell when the database has changed.
- **Disconnect** stops the uploads. What's already in the cloud is left there.

QSOXchange can see only its own folder, nothing else in your OneDrive or Dropbox, and your backups go nowhere but your own account.
One provider is connected at a time. Google Drive is to follow.

Rather keep it simple? Choosing a folder that OneDrive, Dropbox or Google Drive already syncs as the backup folder works too. Keep
the database itself out of a synced folder, though: syncing a database while it's open can damage it.

### Your settings in one file

> **New in 26.12.38.**

**Settings › Backups › Your settings** keeps all of QSOXchange's settings in one `.zip`:

- **Save settings to a file…**: your settings (station, keyer, logbooks and the rest), your own contest files, voice keyer
  recordings, and the window's size, layout and preferences (panels, spectrum colours, filters).
- **Restore settings from a file…**: puts them back, on this computer or another, and restarts QSOXchange. The settings it
  replaces are kept as `settings-before-restore.json` in the settings folder.

Your logs aren't in it: they're in your database and its backups. Files QSOXchange downloads again by itself (MASTER.SCP, the
country file, park lists) and the cloud sign-in are left out. **The file holds your passwords and keys**, so keep it somewhere
safe.

### ADIF backups as you log

> **New in 26.12.36.**

**Settings › Backups** can also keep each log as an `.adi` file in as many folders as you like: a second drive, a USB stick, a
network share or a synced folder. Each is rewritten within a few seconds of a change. A folder that can't be written is said so and
tried again, without holding up logging or the other folders. An `.adi` file opens in any logger.

### Restoring a backup

1. Close QSOXchange.
2. Copy the backup you want out of the Backups folder (don't move it: keep the original).
3. **Log ▾ › Open database…** and choose the copy, or put it in place of your `.qsodb` file.

## Other files

Settings, lookup files and recordings are in QSOXchange's settings folder: see [Settings](Settings#where-settings-are-kept).

## Moving to a new computer

1. Install QSOXchange on the new computer.
2. Copy your `.qsodb` file (and, if you like, the Backups folder) to the new computer's `Documents/QSOXchange` folder.
3. To bring your settings, voice recordings and custom contests too, use **Settings › Backups › Save settings to a file…** on
   the old computer and **Restore settings from a file…** on the new one (or copy the settings folder across).
4. **Log ▾ › Open database…** if it isn't opened by itself.

If you use [Chat](Chat), your callsign is registered to the old computer: copying the settings folder brings its key across.
