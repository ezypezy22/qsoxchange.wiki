# Contest tools

## Contest info

A tile at the top of the side column in contest logs, after N1MM+'s Info window. It can be popped out.

- **The score** at a glance.
- **Rate**: an hour's worth at the last 10 minutes' pace, the last hour, and the last 100 contacts; time since the last contact; a
  chart of contacts per hour.
- **Gray line** at your station (from your grid) and at the country of the call being entered, flagging when either or both are
  within 45 minutes of sunrise or sunset.
- **When you were last spotted.**
- **Rate graph**: contacts per 10 minutes or per hour through the whole contest, with your best 60 minutes (anywhere, not just on
  the hour) marked.

From 26.12.40, **On and off time** and **contacts by band** have panels of their own under the log (see below), and
**Rate graph**, **Report** and **Replay** sit together under the rate chart.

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

**Targets** (from 26.12.40): choose **Score** or **QSOs** under the figures and type what you're aiming for, or press **Beat
2025** for 5% over the year before's finish; it's kept for each contest, so next year's log of it starts with it. Pace then shows
where the target expects you by now, along the other year's run where there is one (contests go faster some hours than others),
otherwise evenly, and how far ahead or behind you are. More than 10% behind for half an hour, and an amber note says so.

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

### QSOs by band

From 26.12.40 the By band panel is a bar for each band, against the busiest, and beside each the **multipliers** first worked
on that band.

### On and off time

From 26.12.40 a panel of its own, under QSOs by band:

- **ON** and **OFF**: time operating (gaps between contacts shorter than a break) and time on breaks. A break is 30 minutes or
  more (an hour in CQ WPX RTTY and WAE RTTY).
- Where the rules limit a single operator's time on the air, the time used against the limit, amber near it and red past it.
- **Fatigue**, while the contest is on: how long you've been on the air since your last break, with a suggestion to take a short
  one after four hours; and, when you've been on the air most of the last hour but worked under 60% of your usual rate (over
  your time on the air before it, once there are two hours of it), **Rate down** with the figures: tired, a band closing, or a
  run gone quiet.
- The break you're on, or the longest; and the time elapsed and left.

### QSO value

From 26.12.40, in contests scored as points times multipliers: what the next contact adds to the score, **plain** or a **new
mult** (and **two mults**, where a contact can be a new zone and a new country at once), worked from your score now and the
average points of your latest contacts on the band you're on; and so **how many plain contacts a new multiplier is worth**. It
grows through the contest: as it does, it's worth leaving a run to hunt multipliers. As in VK Contest Analyzer.

## Panels under the log

In a contest log, from 26.12.39, **Pace**, **Missing mults**, **QSOs by band**, the **gauges** and the **DX cluster** sit under the
log, in columns, and from 26.12.40 **On and off time** and **QSO value** too: Pace, QSOs by band, On and off time and QSO value
in the first column, then Missing mults, the gauges and the DX cluster.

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
- **When bands were open** (from 26.12.40): a grid of each band hour by hour, the brighter the more contacts, to everywhere or
  to one continent: when 40 m opened to Europe, say.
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
- **Fatigue as it was then**: how long you'd been on the air since a break, and any hour well under your usual rate.

## Contest time: periods and blocks

From 26.12.40, in contests run in operating periods or time blocks (the NZART and WIA field days, Trans-Tasman, the Memorial and
Sangster), **Contest time** shows the period or block you're in and the time left ("Period 1 of 2: 3h12 left"), or between
periods, when the next starts ("Break: period 2 starts in 0h45"); and, where a block lets stations be worked again, "each station
again in the next". John Moyle shows its hourly block inside its period too.

## Multi-operator stations

From 26.12.40:

- **Who's at the radio**: with operators in the log setup (**Operators**, such as `VK2YI VK2ABC`), an **Op:** picker at the end of
  the entry line's band row says who's operating. Each contact is logged with them (WSJT-X's too), and the pick is kept for each
  log. A computer joined to a [shared log](Shared-Logging) logs as the callsign it joined with.
- **The Op column**, right of Status, shows who made each contact in a multi-operator log (by its category), in a shared log,
  and once any contact says (imported from N1MM+, say). A contact that doesn't say shows the station's callsign.
- **The 10-minute rule**: in a MULTI-OP entry with one transmitter, a chip on the entry line shows how long the station must stay
  on its band (10 minutes from its first contact there), and turns red when the entry line is on another band too soon. It
  can't tell a run station's contacts from a multiplier station's, so every contact counts as the run station's.
- The **contest report** lists each operator's contacts and time on the air.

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
