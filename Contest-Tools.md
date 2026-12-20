# Contest tools

## Contest info

A tile at the top of the side column in contest logs, after N1MM+'s Info window. It can be popped out.

- **The score** at a glance.
- **Rate**: an hour's worth at the last 10 minutes' pace, the last hour, and the last 100 contacts; time since the last contact; a
  chart of contacts per hour.
- **On and off time**: a gap of 30 minutes or more is a break (an hour in CQ WPX RTTY). The longest break, any break going on
  now, time elapsed and time left. Where the rules limit a single operator's time on the air, the time used against the limit,
  amber near it and red past it (from 26.12.33).
- **Fatigue** (from 26.12.40): while the contest is on, how long you've been on the air since your last break, with a
  suggestion to take a short one after four hours; and, when you've been on the air most of the last hour but worked under
  60% of your usual rate (over your time on the air before it, once there are two hours of it), **Rate down** with the
  figures: tired, a band closing, or a run gone quiet. Point at either for more.
- **Gray line** at your station (from your grid) and at the country of the call being entered, flagging when either or both are
  within 45 minutes of sunrise or sunset.
- **Contacts by band**, and when you were last spotted.
- **Rate graph**: contacts per 10 minutes or per hour through the whole contest, with your best 60 minutes (anywhere, not just on
  the hour) marked.

[Mission control](The-Screen#mission-control) shows the score, rate and latest contacts on a second screen.

## Pace, Missing mults and gauges

From 26.12.39, three panels show how a contest is going, as VK Contest Analyzer does. They're in contest logs
only, not park or summit activations, and hidden in the Minimal view. Point at any figure for what it means.

### Pace

How you're going, and how you're going against the same contest in another year. The other years are your earlier logs of the
same contest in the database: import one with **Log › Import** to compare against it.

- **QSOs**, **Mults**, **Last hour** (contacts in the last 60 minutes) and **Avg / hour**, large. With another year, each has the
  difference from that year at the same point in the contest under it, green ahead and red behind.
- **Time** into the contest, and where this pace would finish.
- **Against** that year (pick one when there are several): the score ahead or behind, and where that year finished.
- **A chart** of contacts over the whole contest: this time solid and shaded, the other year dashed, now a dotted line. **Hover over
  it** for the rate at that time (the contacts in the hour up to it), with the QSOs and mults by then, this year and the other.

### Missing mults

The multipliers not worked yet: zones, countries, states, sections, shires and the like, wherever the contest's multipliers are a
list to work through. Where they count on each band, it follows the entry line's band (or pick another).

- **Worked of all there are**, and how many to go.
- **Spotted now** at the top: the missing ones spotted in the last half hour. Click one to tune to it and fill in the call.
- The rest as chips, lit where spotted.

Contests counting prefixes, calls or references (CQ WPX, say) have nothing to list, and say so.

### Gauges

Dials for **Total QSOs** (dupes and invalid ones too), **Valid QSOs**, **Score** and **Mults**, and the **Countries**, **CQ zones**
(of 40), **Band countries** (each country once on each band) and **% zones** worked, in any contest. Countries and zones come from
each contact's own, or its call's in the country file. Where the contest's multipliers are a list, each kind gets a dial against
all there are, and its percentage. The figure in the middle is the whole number (2,442,068), and the scales grow as you pass them.

## Panels under the log

In a contest log, from 26.12.39, **Pace**, **Missing mults**, **By band**, the **gauges** and the **DX cluster** sit under the log,
in columns: Pace above By band, then Missing mults, the gauges and the DX cluster.

- **Move a panel** by the grip on its top edge: above or below another to stack them, or between columns for a column of its own.
- **Taller or shorter**: drag a panel's bottom edge, or the row's edge next to the log. **Wider or narrower**: drag a column's
  right edge. Double-click an edge to go back.
- A panel is never so short that its main part (the gauges, Pace's chart, the count) is cut off, nor taller than all it shows. The
  columns stay on one line, sharing the width; the DX cluster keeps the width that's left.
- **⇥** on a panel sends it to the side panels, and **⇤** there brings it back.
- **View ▾ › Reset panel layout** puts them back as they started.

## Contest report

*New in 26.12.40.* How the contest went, in one window: **Log ▾ › Contest report…**, or **Report** under the rate chart in
Contest info. It works during the contest too, for how it's going so far.

- **The figures**: the claimed score, QSOs, points, mults, dupes and invalid contacts; time on and off the air; your rate over
  your time on the air; the best 60 minutes and the best 10 minutes, anywhere in the contest (not just on the hour).
- **Against the year before**, from your earlier log of the same contest, at its end.
- **Hour by hour**: each hour's contacts, by band. Hover over an hour for its count. The hours you were on the air but at
  under 60% of your own rate are shaded.
- **By band**: each band's QSOs, points, the multipliers first worked on it, dupes, and its share of the contacts.
- **Time off** (every break, longest first) and the **slow hours**.
- **Where**: continents, and the most-worked countries.
- **Operators**, in a multi-operator log: each one's contacts and time on the air.
- **Dupes**, the stations worked twice, and **not counted**: why contacts didn't count.

**Copy as text** puts a plain summary on the clipboard, for a soapbox, a reflector or a club newsletter.

## Score replay

*New in 26.12.40.* The contest played back: **Log ▾ › Score replay…**, or **Replay** in Contest info.

- **▶ Play** runs it at 10 minutes, an hour or 4 hours a second; drag the slider, or click or drag along the score chart, to
  go to any minute.
- At that minute: the **score, QSOs, mults and the last hour's rate**, each with the difference from the year before at the
  same point (green ahead, red behind), from your earlier logs of the contest.
- **The score over the whole contest**, this year solid and the other dashed, with where you are on it.
- **Each band's contacts** by then, and **the latest contacts**, with new multipliers marked **MULT** and dupes struck out.

## Cabrillo

**Log ▾ › Cabrillo…** previews the Cabrillo 3.0 file, with the contest names [vklogchecker.com](https://www.vklogchecker.com) and the
other log checkers expect, and checks the log first. At the top it lists:

- **Errors to fix**: no callsign, a category not chosen or not the contest's, a mode the contest doesn't have, a callsign that
  doesn't look like one, no contacts.
- **Warnings**: contacts that won't count or have an exchange problem, contacts out of time order, a serial number sent twice,
  dupes, no email or name, a multi-operator entry with no operators.

Click a contact in the list to edit it. With errors, **Save as…** becomes **Save anyway…**.

Your name, email and address in the header come from your station details (Settings, or the setup guide).

## Score sheet

**Log ▾ › Score sheet** writes per-band log sheets (CSV) with the period, points, running total and new multipliers for each contact,
plus a band and mode summary. This is what the Jock White Field Day summary sheet and the NZART VHF contests ask for. See
[VK Shires and NZART](VK-Shires-and-NZART).

## QTCs (WAE)

In the WAE DX contest, stations outside Europe send **QTCs** (reports of earlier contacts) to European stations.

- **QTC…** (or **Ctrl+Z**, as in N1MM+) opens the QTC window for the European station on the entry line. It lists contacts not yet
  reported (not with that station), up to ten at a time and ten in all to each station. Type how many to send; the oldest contacts
  are taken.
- It shows the series (such as 1/10) and what to read out: time, call and serial number. They're logged as rows of their own, with a
  **Series** column in the log.
- **Snd Hdr** and **Snd 1** to **Snd 10** grey out each line as you send it. **Clear** starts over.
- **Use voice** (off unless you turn it on) speaks each QTC over the radio, using the computer's speech: digits for the time and
  serial, the phonetic alphabet for the call. It plays through the voice keyer's output and key.

QTCs score a point each and go into Cabrillo as QTC lines (not into ADIF).

## Contest rules

[Contests](Contests) lists the contests and what to set up. [Custom contests](Custom-Contests) covers changing a contest's rules.
