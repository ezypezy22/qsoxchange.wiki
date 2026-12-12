# Logging contacts

## The entry line

1. **Type a callsign.** As you type, the check line underneath shows:
   - in a contest: **DUPE**, the points, and any new multiplier;
   - in a general log: the station's DXCC country, continent and CQ/ITU zones, and whether it's a **new country (ATNO)**, or new on
     this band or mode;
   - **Super Check Partial** matches from MASTER.SCP and your log, plus N+1 calls (one character different). Calls already in the
     log are highlighted; click one to use it.
   - QRZ.com's name and location, if turned on.
2. **Space** (or **Tab**) moves to the next field. **Enter** logs. **Esc** stops sending and leaves what you typed (from 26.12.31); **Alt+W** or **Wipe** clears the line. In a contest, ESM can make Enter send the messages too: see [Keyer](Keyer#esm-enter-sends-messages).
3. While a callsign is being typed, the log below shows only contacts with that station.

### The fields

- **Contest:** Call → RST sent → RST received → serial, number and locator (whatever the contest's exchange is). **Space** skips the
  reports, which already hold 59 or 599, and goes from the call straight to what's received, as in N1MM+; **Tab** stops at them
  (26.12.30 on). In FT8 and other modes without a usual report, Space stops at them too.
- **General log:** Call → RST sent → RST received → Name → Comment.

Tab does the same as Space, and also works in Name and Comment (where Space types a space). Tab stops on the **Log** button after
the last field; **Shift+Tab** goes back. Both wrap round to the call.

### Reports

The report boxes start at **59** on phone and **599** on CW and RTTY, as in N1MM+. Modes that report in dB (FT8, FT4) start empty.
Moving into a box puts the cursor at the end, so **Backspace** and **5** make it 55. A box takes no more digits than the report
has.

### Band and mode

The band buttons go across the top of the entry panel. Under each, marks show what's been worked on that band, for Phone, CW and
Data: the call being entered worked (amber) or confirmed (green), or faintly, its country. The mode you're on is the taller mark.
Point at a band for details.

- **With the radio connected** (see [Radio control](Radio-Control)), band, mode and frequency follow the radio.
- **Without one**, click a band button, use the **Mode** list, or press **Alt+Up/Down** (band) and **Alt+Left/Right** (mode).

### Logging at another time

Without radio control, a **clock button** at the end of the band row lets you type the time, for a contact made earlier. A time more
than a minute ahead is flagged as in the future.

### The buttons

On the same row as the F-keys:

- **Run** and **S&P** (see [Keyer](Keyer))
- **F1–F12** keyer messages, and CQ repeat
- **Stop**, **Wipe** (clear), **Edit** (the latest contact), **QRZ** (open the station on QRZ.com) and **Spot** (spot the station on
  the cluster, see [DX cluster and spots](DX-Cluster-and-Spots))

The **?** by Call shows the keyboard tips.

### Closing with a contact not logged

Closing QSOXchange with a call still on the entry line asks first: go back and log it, or close without logging.

## The log

- **Sort**: click a column header. **↑ Latest** (or **↑ Top** when sorted) appears when you've scrolled down; **Latest** also puts the
  log back in its own order, newest first.
- **Search**: **Ctrl+F** (⌘F on a Mac) finds a callsign.
- **Dates** (general logs): From and To narrow the log, the country counts and ADIF exports.
- **Select**: click a contact. Arrow keys, Page Up/Down, Home and End move. **Ctrl/⌘-click** adds or removes one, **Shift-click**
  selects a run, **Shift+arrows** extend it, **Ctrl/⌘+A** selects all. **Esc** or **Clear** drops the selection.
- **Edit**: double-click a contact, press **Enter** on it, or right-click › **Edit**. The edit window has **Look up on QRZ** to fill
  a blank name, QTH, grid and state. General logs also have **State** and **IOTA** boxes, for the [awards](Awards#state-and-iota).
- **Delete**: the **Delete** key, or right-click › **Delete**. It asks for a second click. Deleted contacts stay hidden in the
  database, so they can be recovered.
- **Right-click** a contact for more: spot it on the cluster, turn the rotator to it, and upload it to QRZ, Club Log or LoTW.

### Columns

General log: UTC, Call, Freq, Mode, Sent, Rcvd, Prefix, Country, Name, then Comment if shown, and the **LoTW·CL·QRZ·eQSL** badges:

| Badge | Outlined | Filled blue |
| --- | --- | --- |
| **L** | uploaded to LoTW | confirmed by LoTW |
| **C** | sent to Club Log | confirmed by QSL card or LoTW |
| **Q** | in your QRZ Logbook | confirmed on QRZ |
| **E** | sent to eQSL | confirmed by eQSL (underlined: the sender is Authenticity Guaranteed) |

In a contest, each contact that's a dupe on its band and mode shows a ⏱ countdown until it can be worked again, where the
contest's rules allow re-working. While sharing a log, an **Op** column shows who made each contact.
