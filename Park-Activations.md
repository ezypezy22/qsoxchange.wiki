# Park activations (POTA, WWFF / VKFF, AUSParks)

> **New in 26.12.26.**

QSOXchange logs park activations for **Parks on the Air (POTA)**, **World Wide Flora & Fauna (WWFF, VKFF in Australia)** and,
from 26.12.39, **AUSParks** (see [AUSParks](#ausparks)),
works in the field without the internet, and makes the files each program takes afterwards. Hunters chasing parks from home are
covered too: see [Hunting parks](#hunting-parks). From 26.12.41 you can log on a laptop and send the contacts home to your main
logger afterwards: see [Field computers](Field-Computers).

## Starting a park log

1. **Log ▾ › New log…**, and under **Type of log** choose **At a park (activating)**.
2. In **Your park (or parks)**, type the park's references, with commas between:
   - a POTA park, such as `AU-1961` (several at once, an n-fer, is fine);
   - a WWFF reference, such as `VKFF-0195` (one at a time);
   - an AUSParks park, such as `AUS-0133` (from 26.12.39).

   Typing `au1961` is fine: it's tidied to `AU-1961`. Type one and QSOXchange offers the same park in the other program (**Two-fer?
   + VKFF-0195 Georges River National Park**), from the park lists.

   From 26.12.36, the parks near you are offered as buttons, from the park lists on your computer, offline: the nearest, if it's
   within 10 km, goes in the box for you to check. A park you type is named, and flagged if it isn't in the list or its listed
   position is more than 50 km from you. The park's details and map show beside the form.
3. Your grid locator is filled in from where you are: see [Your grid in the field](#your-grid-in-the-field). An unnamed log is
   named after the park and the date.

It's a general log underneath, so name and QTH lookups, DXCC, Awards and the online logbooks work as usual. A park log opens in the
**POTA** view (under **View ▾**), with only what an activation needs.

## The rules it follows

| | POTA | WWFF / VKFF | AUSParks |
| --- | --- | --- | --- |
| **A valid activation** | 10 contacts at a park in one UTC day (sessions that day add up) | 10 for VKFF, 44 for WWFF elsewhere, built up over any number of activations | 10, built up over any number of visits to the park, counted across all your logs |
| **Duplicates** | the same call on the same band and mode (CW, phone or data) on the same UTC day | the same | the same |
| **Several parks** | an n-fer: each park gets the contacts | one reference at a time | alongside POTA and WWFF, for a three-fer |

Any mode counts, VHF and UHF simplex too, but not through a repeater, IRLP or EchoLink. You and your gear must be inside the park.
QSOXchange can't check those two: they're up to you. Log every contact, even short of an activation, so the hunters get credit.

## While you're operating

- **The strip** over the logging screen (from 26.12.36) says **Activating** your park, with its name and today's count toward
  ten.
- **The Role column** tags each contact: **Activation**, **P2P**, **Dupe**, or **Check** for a park that isn't one (hover for
  why).
- **Park** on the entry line: the other station's park for a park-to-park contact (empty for a hunter). Its name shows below.
- **DUPE** shows as you type a call already worked on that band and mode today, with when it can be worked again (00:00 UTC).
  A dupe logged anyway is marked one straight away, and doesn't count toward the ten (from 26.12.36).
- **The call is bigger**, and the **Park activation** panel shows the last five contacts, for a pile-up.
- The **Park activation** panel:
  - each reference's count against what it needs, and when a POTA park reached ten;
  - **New UTC day in …**, when POTA's count starts again (amber for the last two hours);
  - the last hour's pace as a bar graph, time on air, contacts by band and mode, and park-to-park ones;
  - sunrise and sunset at the park;
  - **Now at**: move to another park, and the next contacts are from there;
  - **Spot me**: spot yourself, a POTA park to POTA and a WWFF reference to ParksnPeaks (needs the internet, such as a phone's
    hotspot). After ten quiet minutes it turns into **Re-spot?**. ParksnPeaks needs your user ID and API key in **Settings ›
    Integrations › ParksnPeaks**;
  - **Summary**: the activation as a picture (the park's map, your call, the park and the numbers) to save and share;
  - **Plan**: see [Before you go](#before-you-go).
- The **Park** panel: each reference's name, type, state, grid square and position, and a map of the park.
- The **Park spots** panel: other activators on the air now, for park-to-park (see [Park spots](#park-spots)).
- **The keyer**: `{PARK}` in a CW message sends your park (`AU 1961`). **POTA messages** on the **Keyer** tab of Settings fills Run with CQ POTA, the
  report, TU, park-to-park and more.
- **Names** are filled in from any of your logs, so the regulars are named without QRZ.com.

## Your grid in the field

> **New in 26.12.36.** Thanks to Morgan, KQ4WLR.

Away from home, the grid locator in Settings is likely wrong. A new park or summit log fills in your grid by itself, and says where
it came from. It tries, in turn:

1. the computer's location service;
2. a GPS plugged in by USB or paired by Bluetooth, one sending NMEA (only ports that say they're a GPS are opened, never a
   radio's);
3. your last known position, from the past three hours;
4. in a park log, the park's listed position, marked to check, as a park can cover several grid squares.

A grid you type is left alone. **Locate**, beside the grid, looks again, in any log. Everyday and contest logs keep the grid from
Settings.

## Working without the internet

A park is often out of reach of the internet, so a park log:

- doesn't fetch confirmations by itself, and doesn't send contacts to QRZ, Club Log, LoTW or eQSL as they're logged (back home,
  **Upload new contacts** sends them; **Fetch confirmations** still works when you ask);
- from 26.12.37, doesn't pop up NEEDED alerts for countries, bands or modes you need (chase-list stations still alert);
- uses what's kept on this computer: the parks' details and maps, looked up when the log was set up or opened with a connection,
  and the park lists (POTA's, VKFF's and, from 26.12.41, AUSParks'), downloaded weekly while you have a park log.

### The park lists

> **New in 26.12.41.**

**Settings › Code and park lists › POTA, VKFF and AUSParks park lists** shows how many parks are on this computer and when they
were downloaded. **Download now** fetches all three (about 10 MB in all), so a laptop going to the field can have them before it
leaves, even with no park log yet. Once they're on the computer, they're downloaded again each week when QSOXchange starts with a
connection, with or without a park log. If you never download them, they're never downloaded.

A [field computer](Field-Computers#lists-kept-up-to-date) and its main logger also share their park lists: switch the laptop on at
home before a trip and it gets the main logger's newer lists.

### Before you go

**Plan** in the activation panel checks what's ready for the field: your call and park set, each park's details and map kept, and
the park lists recent. **Get ready** fetches what's missing, while you still have the internet.

It also writes an **alert** (when, where, bands and modes). POTA and ParksnPeaks take alerts only on their own pages, so **Copy,
and open POTA** (or ParksnPeaks) copies it and opens the page, to paste it in.

## Afterwards: the upload files

**Log ▾ › Park upload files…** writes the files the programs take, without duplicates:

- **for pota.app**: one for each POTA park and UTC day, `CALL@PARK-YYYYMMDD.adi`, with the park in `MY_SIG_INFO`;
- **for the WWFF (VKFF) log manager**: one for each reference, `CALL@REF YYYYMMDD.adi` (a `-` for any `/` in the call), with
  `MY_SIG` WWFF.

A park-to-park contact carries the other station's reference of the same program. **Export ADIF** writes the parks too: POTA's in
`MY_SIG` and `SIG`, WWFF's in `MY_WWFF_REF` and `WWFF_REF`.

## AUSParks

> **New in 26.12.39.** AUSParks starts on 1 January 2027: only contacts from then count.

[AUSParks](https://ausparks.com) is Australia's own park program, with its own references (`AUS-0133`), separate from POTA's
`AU-` parks and VKFF.

- **Its park list is built in:** all 9,237 parks, named, placed and mapped offline, among the **Parks near you** and offered as
  the same park in POTA or VKFF (**Three-fer?** for Georges River: `AU-1961`, `VKFF-0195`, `AUS-2733`). From 26.12.41,
  **Download now** in **Settings › Code and park lists** fetches the latest with POTA's and VKFF's (see
  [The park lists](#the-park-lists)). Or click **Download CSV** on [ausparks.com/parks.php](https://ausparks.com/parks.php) with
  no filters, and load it in **Settings › Code and park lists › AUSParks park list › Load a newer list…**.
- **Its ten contacts can build up over visits.** The activation panel counts every contact from that park in all your logs
  (each station once per band, mode and UTC day), marked **AUSParks, every visit**.
- **Park-to-park:** type the other station's `AUS-` park in **Park**, as for POTA and WWFF.
- **Hunting:** **AUSParks parks hunted** in Awards counts each park worked once. AUSParks hasn't published its award levels yet,
  so the levels shown are milestones.
- **Alerts:** **Plan › Copy, and open AUSParks** copies the alert and opens its upcoming activations page.
- **Not yet:** AUSParks has no spotting or upload for apps. Spot yourself on [ausparks.com/spots.php](https://ausparks.com/spots.php)
  and upload your log on its website once it opens. **Export ADIF** writes an AUSParks-only contact with `MY_SIG` AUSPARKS and
  `MY_SIG_INFO`; the upload file will follow when AUSParks publishes its format. AUSParks references are never put in POTA's or
  WWFF's files.

## Park spots

The **Park spots** panel lists the activators on the air now, from POTA and ParksnPeaks, newest first, refreshed each minute. Tick
your band to see only its spots, or choose POTA, WWFF or (from 26.12.41) AUSParks. From 26.12.39, a **country** filter lists the countries with spots now,
busiest first (POTA's and WWFF's references for the same country together), and the choice is kept. Click one to tune to it and fill in its call and park. A park you haven't
worked is marked **NEW**. It's in the POTA view. From 26.12.36 it's hidden in the Minimal, Standard and Advanced views: **＋ Park
spots** at the foot of the side panels brings it back, and it stays.

## Hunting parks

From your everyday log:

- click a spot in **Park spots** (bring the panel back with **＋ Park spots** first): the park goes on the entry line beside the call (**Park AU-1961 · Georges River National
  Park ✕**) and is logged with the contact;
- or just type the call (from 26.12.41, thanks to Morgan, KQ4WLR): a station POTA or ParksnPeaks has spotted at a park on your
  band gets its park filled in beside the call, marked **(from spots)**, and logged with the contact. A station spotted at two
  parks on that band (a two-fer) gets both. A spot on another band is only offered beside the call (**Spotted at US-2946 … on
  40m: use it?**), to click, as the activator may have moved on. **✕** takes it off. This works while **Park spots** is showing,
  or in a summit log, and needs the internet; spots are fetched at most once a minute;
- or set a contact's **Park** in its edit window (double-click it in the log).

To spot an activator you're working, so other hunters find them, tick **POTA/SOTA activation** in the spot box: see
[Spotting a park or summit activator](DX-Cluster-and-Spots#spotting-a-park-or-summit-activator).

Parks are kept in the contact's ADIF fields (`POTA_REF`, `WWFF_REF`, `SIG` and `SIG_INFO`), so they go out in exports and to the
online logs. The log's **Role** column tags the contact **Hunt** (from 26.12.36). **Awards** has **POTA parks hunted** and **WWFF references hunted**.
