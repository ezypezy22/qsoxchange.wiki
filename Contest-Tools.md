# Contest tools

## Contest info

A tile at the top of the side column in contest logs, after N1MM+'s Info window. It can be popped out.

- **The score** at a glance.
- **Rate**: an hour's worth at the last 10 minutes' pace, the last hour, and the last 100 contacts; time since the last contact; a
  chart of contacts per hour.
- **On and off time**: a gap of 30 minutes or more is a break (an hour in CQ WPX RTTY). The longest break, any break going on
  now, time elapsed and time left. Where the rules limit a single operator's time on the air, the time used against the limit,
  amber near it and red past it (from 26.12.33).
- **Gray line** at your station (from your grid) and at the country of the call being entered, flagging when either or both are
  within 45 minutes of sunrise or sunset.
- **Contacts by band**, and when you were last spotted.
- **Rate graph**: contacts per 10 minutes or per hour through the whole contest, with your best 60 minutes (anywhere, not just on
  the hour) marked.

[Mission control](The-Screen#mission-control) shows the score, rate and latest contacts on a second screen.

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
