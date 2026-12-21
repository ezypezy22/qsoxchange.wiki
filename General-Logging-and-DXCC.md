# General logging and DXCC

A **General logging (DX)** log is an everyday logbook: no contest period, no scoring and no dupes. It covers every band from 2190 m
up, with ADIF modes (SSB, CW, FT8, FT4, RTTY…), and each contact can have a name, QTH, comment, and QSL card, LoTW and eQSL status.

Countries come from the **cty.csv** country file. It downloads by itself when missing or more than a week old; you can also fetch
it under **Settings › Country file**.

## As you type a call

The entry line shows the station's DXCC country, continent and CQ/ITU zones, and whether it's:

- **ATNO**: an all-time new one, a country not in your log;
- **new on this band**, or **new on this mode** (Phone, CW or Data).

The marks under the band buttons show where the station and its country have been worked and confirmed.

From 26.12.36, all of these count **every log in your database**, not only the open one, so a country worked in a contest isn't
new in your everyday log.

**Worked before** (from 26.12.36), beside the band strip, is a table of every band by phone, CW and data: the call you're typing
in bold and its country faint, each marked worked or confirmed, across every log in your database.

## The side panel

- **DXCC countries**: countries worked and confirmed overall, and buttons for **Award progress**, **▶ Time-lapse** and
  **Year in review**. From 26.12.39, **Show missing** lists the countries worked but not confirmed, with the stations worked in
  each (call, band and mode), to chase a QSL from; the DXCC award has it as **Worked, not confirmed**. From 26.12.40 each
  station there opens its QRZ.com page (QSL route, manager, OQRS), and **✉** marks its card as asked for, kept as ADIF's
  QSL_RCVD R (so it goes out with exports); it leaves the list once confirmed. **What you need** lists every country still
  missing a band (see below).
- **Gray line** (from 26.12.40): the countries you need (never worked, or not confirmed) in the gray line with you now, and at
  your next sunset and sunrise, with their times: the times for a long-path or low-band contact. **NEW** is never worked, **QSL**
  worked but not confirmed. It needs your grid in Settings.
- **By band**: worked and confirmed by band and by Phone, CW and Data, and **When bands open**.
- **Worked before**: your earlier contacts with the call being typed.
- **Chase list** (from 26.12.36): stations and countries you're after, on any band or only some. What's spotted goes to the top
  (click it to go there), then those on a DXpedition now or soon. You're alerted when one is spotted or decoded in WSJT-X, and each
  is ticked off once worked. It suggests DXpeditions to countries you haven't worked, and is kept in your database.

The From and To dates above the log narrow the log and these counts (for example, contacts since 1 January 2026).

## Parks and summits you work

A contact's park or summit, set in its edit window or from a park spot, goes with it for the hunter and chaser awards. Once the log
has one, a **Role** column tags those contacts **Hunt** (a park) or **Chase** (a summit). See [Park activations](Park-Activations#hunting-parks)
and [Summit activations](Summit-Activations#chasing-summits).

## "New one!"

Log a first contact with a country, or with a country on a new band or mode, and it's celebrated: a **NEW ONE!**, **NEW BAND!** or
**NEW MODE!** banner with sparks, and rings from the country on the world map. Reaching 100, 150, 200, 250, 275 or 300 countries,
or the Honor Roll's 331, gets a bigger show. Click to dismiss.

## What you need

From 26.12.40, **What you need** on the DXCC countries panel lists every country still missing a band (in a mode, or any),
new countries first, then those nearest done. Beside each missing band, the hours it has been busiest to that country's
continent in your log (`40 18–21Z`): when to look. Search, pick the bands, or show new countries only.

## Award progress

For every award in one place (CQ WAZ, WAC, CQ WPX, WAS, IOTA, the DX Marathon and VUCC as well), see [Awards](Awards).

**Award progress** on the DXCC tile shows every current DXCC entity against your log, in **Mixed**, **Phone**, **CW** and **Data**:

- confirmed and worked counts;
- how many more for **DXCC** (100), the **Honor Roll** and **#1 Honor Roll**;
- the **DXCC Challenge** (band-countries, 160 to 6 m) and **5-Band DXCC**.

A grid shows each country on each band (**W** worked, **✓** confirmed) and an **Any** column for any band. Search it, filter it to
what's not confirmed or not worked, and narrow it with the band and **Any mode** filters.

"Confirmed" means by LoTW or QSL card, as the ARRL counts it. A tick adds QRZ.com confirmations.

**Over time** charts countries worked and confirmed, month by month, with DXCC's 100 marked.

## When bands open

On the By band tile: a chart of your contacts by band and UTC hour, shaded by how many, showing when each band has been open from
your station. Filter by continent, mode and month (for the seasons). Point at an hour for its count and top countries; **Show
numbers** writes the counts in.

## Time-lapse

**▶ Time-lapse** replays your whole log on a world map: each contact glows where the station was, countries light up as they're
first worked, and the month, contacts and DXCC count run along the top. Play, pause, use the slider, choose 20, 40 or 80 seconds,
and **Save video** records it as a WebM.

## Year in review

**Year in review** tells a year on the air in eight story cards: contacts, countries and the new ones, the furthest contact, the
busiest day and hour, the favourite band and mode, the rarest catch, the holidays (your first contact of the year, and Christmas
Day's and New Year's Day's contacts and countries; from 26.12.38), and the year in numbers. They move on by themselves (or click,
or use the arrow keys). **Save this card** saves one as a square picture.

## See also

- [Online logbooks and confirmations](Online-Logbooks-and-Confirmations): getting confirmations in.
- [DX cluster and spots](DX-Cluster-and-Spots): finding the countries you need.
- [World map](World-Map): the DXCC layer colours the map by worked and confirmed.
