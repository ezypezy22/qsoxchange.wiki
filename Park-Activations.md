# Park activations (POTA, WWFF / VKFF)

> **New in 26.12.26.**

QSOXchange logs park activations for **Parks on the Air (POTA)** and **World Wide Flora & Fauna (WWFF, VKFF in Australia)**,
works in the field without the internet, and makes the files each program takes afterwards. Hunters chasing parks from home are
covered too: see [Hunting parks](#hunting-parks).

## Starting a park log

1. **Log ▾ › New log…**, and under **Type of log** choose **At a park (activating)**.
2. In **Your park (or parks)**, type the park's references, with commas between:
   - a POTA park, such as `AU-1961` (several at once, an n-fer, is fine);
   - a WWFF reference, such as `VKFF-0195` (one at a time).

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

| | POTA | WWFF / VKFF |
| --- | --- | --- |
| **A valid activation** | 10 contacts at a park in one UTC day (sessions that day add up) | 10 for VKFF, 44 for WWFF elsewhere, built up over any number of activations |
| **Duplicates** | the same call on the same band and mode (CW, phone or data) on the same UTC day | the same |
| **Several parks** | an n-fer: each park gets the contacts | one reference at a time |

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
  and the park lists (POTA's and VKFF's), downloaded weekly while you have a park log.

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

## Park spots

The **Park spots** panel lists the activators on the air now, from POTA and ParksnPeaks, newest first, refreshed each minute. Tick
your band to see only its spots, or choose POTA or WWFF. Click one to tune to it and fill in its call and park. A park you haven't
worked is marked **NEW**. It's in the POTA view. From 26.12.36 it's hidden in the Minimal, Standard and Advanced views: **＋ Park
spots** at the foot of the side panels brings it back, and it stays.

## Hunting parks

From your everyday log:

- click a spot in **Park spots** (bring the panel back with **＋ Park spots** first): the park goes on the entry line beside the call (**Park AU-1961 · Georges River National
  Park ✕**) and is logged with the contact;
- or set a contact's **Park** in its edit window (double-click it in the log).

Parks are kept in the contact's ADIF fields (`POTA_REF`, `WWFF_REF`, `SIG` and `SIG_INFO`), so they go out in exports and to the
online logs. The log's **Role** column tags the contact **Hunt** (from 26.12.36). **Awards** has **POTA parks hunted** and **WWFF references hunted**.
