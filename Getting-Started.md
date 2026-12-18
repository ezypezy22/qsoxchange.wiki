# Getting started

## The setup guide

A new install opens a short guide. It asks for:

1. **Your station:** callsign, grid locator, name, email and address. These fill in new logs and Cabrillo headers, and your grid
   is used for beam headings, distances and the gray line.
2. **Online logbooks:** QRZ.com, Club Log, LoTW and eQSL (see [Online logbooks and confirmations](Online-Logbooks-and-Confirmations)).
3. **The DX cluster** (see [DX cluster and spots](DX-Cluster-and-Spots)).
4. **Chat** (see [Chat](Chat)).
5. **Backups and updates.**
6. An offer to set up your **radio** (see [Radio control](Radio-Control)).

Skip any step, or the whole guide. Everything can be changed later in **Settings**, and **About › Run the setup guide…** goes
through it again.

## Your database and logs

All your logs live in **one database file**, as in N1MM+. By default it's `Documents/QSOXchange/QSOXchange.qsodb`.

- **Everyday logging** and **each contest** get a log of their own inside it.
- Each contact is written to disk the moment it's logged.
- Deleted contacts and deleted logs stay in the file, hidden, so a mistaken delete can be recovered.

On start, QSOXchange opens the database and log you used last (on macOS it asks first, because macOS asks before an app opens
Documents). You can turn that off in **About** or on the start screen.

**Log ▾** in the title bar has **Open database…** and **New database…**, as well as the logs.

### Choosing a log

The log chooser lists each log with its name, type, station, number of contacts and when it was last used. Type to narrow the list
by any of those; the arrow keys and Enter pick one, and Esc clears the search. Logs can be renamed and deleted here, and pinned to
the top with **📌** (from 26.12.33): pins are kept in the database, so they go with it to another computer.

### A new log

Choose **New log**, then pick the **Type of log** (from 26.12.36):

- **Contest**: a second dropdown, **Contest**, lists the contests, grouped by region (Worldwide, Australia & Oceania, North
  America, Asia, Europe). Set the start time, your callsign, category and exchange. See [Contests](Contests).
- **General Logging (DX)** for an everyday logbook, with no contest rules. Hunting parks and chasing summits from home is logged
  here too. See [General logging and DXCC](General-Logging-and-DXCC).
- **At a park (activating)**: a POTA or WWFF activation. See [Park activations](Park-Activations).
- **On a summit (activating)**: a SOTA activation. See [Summit activations](Summit-Activations).

A log is given a suggested name (such as "CQWW CW 2026"), which you can change. A park or summit log left unnamed is named after
the park or summit and the date.

Your grid locator comes from Settings. A new park or summit log fills it in from where you are instead, and **Locate** beside it
looks again in any log: see [Park activations](Park-Activations#your-grid-in-the-field).

## Bringing logs in

**Import log file…**, in the log chooser (**Log ▾ › Open log…**, or the start screen), takes:

- an **ADIF** file (from N1MM+ or another contest logger, it makes a new log for the contest named in the file);
- an **N1MM+ database** (`.s3db`): a new log for each contest in it that QSOXchange has;
- a **`.qsox`** single-log file from an earlier QSOXchange, or an OpenVKCL **`.ovkcl`** log.

The file is read from a copy and left as it was. See [Import and export](Import-and-Export).

## Then

- Learn [the screen](The-Screen) and its three views.
- Start [logging contacts](Logging-Contacts).
- Connect your [radio](Radio-Control).
