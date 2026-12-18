# Your data and backups

## Your database

All your logs are in **one SQLite database file** (`.qsodb`), by default `Documents/QSOXchange/QSOXchange.qsodb`.

- Each contact is written to disk the moment it's logged.
- **Deleted contacts and deleted logs stay in the file, hidden**, so a mistaken delete can be recovered.
- You can have more than one database (one for a club or a DXpedition, say): **Log ▾ › New database…** and **Open database…**.
- Opening a log in a newer QSOXchange adds any new columns without changing its version, so an older QSOXchange can still open it.

Don't open the same database from two computers over a network share: use [Shared logging](Shared-Logging) instead.

## Backups

QSOXchange copies the whole database into a **Backups** folder beside it (or a folder you choose):

- when it's opened,
- every hour while it's open,
- when QSOXchange closes (its windows go at once, and the copy finishes out of sight: with a big log, QSOXchange can still be
  running for a few seconds),

each time only if it has changed. The newest **20** are kept.

**Settings › Backups** has **Back up now**, how many to keep, where, and the newest backup's time.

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
3. To bring your settings, voice recordings and custom contests too, copy the settings folder across.
4. **Log ▾ › Open database…** if it isn't opened by itself.

If you use [Chat](Chat), your callsign is registered to the old computer: copying the settings folder brings its key across.
