# Import and export

## Bringing in a whole log

**Import log file…**, in the log chooser (**Log ▾ › Open log…**, or the start screen), makes **new logs** in your database from:

| File | What happens |
| --- | --- |
| **ADIF from N1MM+** (or another contest logger) | A new log for the contest named in the file, with your callsign and the contest start, and its contacts, including exchanges N1MM+ writes (CQ WW zone, Sweepstakes precedence, check and section, ARRL DX state, JIDX prefecture, All Asian age). A file for a contest QSOXchange doesn't have is refused; use Import ADIF instead. |
| **N1MM+ database** (`.s3db`) | A new log for each contest in it that QSOXchange has, with the callsign and CQ zone from the database. Contests QSOXchange doesn't have are listed as skipped. WAE QTCs come in too, and contacts N1MM+ hasn't yet written into the main file (its `-wal` file). From 26.12.40 N1MM+'s everyday **DX** logs come in as general logs (a contact logged twice within a minute comes in once), a VK shire or years licensed comes with each contact, VK Shires, ARRL 10 Meter, Trans-Tasman (VKTTRTTY) and Remembrance Day (VK_RD_RTTY) logs are recognised, and an IARU HF log keeps the zone it sent. |
| **`.qsox`** (an earlier QSOXchange log) or **`.ovkcl`** (OpenVKCL) | A new log, deleted contacts included. |

The file is read from a copy and never changed. Double-clicking a `.qsox` or `.ovkcl` file also imports it; double-clicking a `.qsodb`
opens that database.

## Adding contacts to a log

**Log ▾ › Import ADIF…** adds contacts from an ADIF file to the **open** log.

- Contacts already in the log are skipped.
- A contest log only takes contacts from the contest period, on its bands and modes.
- An optional **date range** imports part of a large file.
- ADIF fields the log has no column for (power, LoTW dates…) are kept and written back out on export.

## Exporting

| Menu | Gives |
| --- | --- |
| **Log ▾ › Export ADIF…** | An ADIF file of the log, optionally for a date range, with the upload and confirmation status for LoTW, Club Log and QRZ. |
| **Log ▾ › Cabrillo…** (contests) | Cabrillo 3.0 for the contest's log checker, after a check of the log. See [Contest tools](Contest-Tools#cabrillo). |
| **Log ▾ › Score sheet** (contests) | Per-band CSV sheets with distance, points and running totals. See [Contest tools](Contest-Tools#score-sheet). |

In a general log, the From and To dates above the log also narrow the ADIF export.

## Record IDs

> **New in 26.12.41.**

Every contact has its own record ID, the same in every copy of it: its database's random ID and a number, such as
`3f9c2a71b0d4-42`. Editing a contact keeps it. **Export ADIF** writes it as `APP_QSOX_RECORD_ID`, and **Import ADIF** reads it
back. A contact imported with an ID that's already in the database is a copy, and gets a new one. A database from before
26.12.41 gets IDs the first time a newer QSOXchange opens it; an older QSOXchange still opens it, and ignores them.

Record IDs are how a [field computer](Field-Computers)'s contacts are sent home only once. Hand-off files (**Log ▾ › Save a
hand-off file…** and **Take a hand-off file…**) are for that: see [No network? Use files](Field-Computers#no-network-use-files).

## Other pictures and files

- **World map**: **⤓** saves a PNG. See [World map](World-Map#saving).
- **Time-lapse**: **Save video** records a WebM.
- **Year in review**: **Save this card** saves a square picture.

A computer joined to someone else's shared log can't import or export: the host does.
