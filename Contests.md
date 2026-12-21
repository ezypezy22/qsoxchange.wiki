# Contests

## Contests included

| Region | Contests |
| --- | --- |
| **Worldwide** | CQ WW DX (CW, SSB) · CQ WW RTTY · CQ WPX (CW, SSB, RTTY) · CQ 160 (CW, SSB) · WW Digi DX (CQ WW DIGI) · International FT Challenge · IARU HF World Championship · CWops CWT · Stew Perry Topband Distance Challenge · K1USN SST · ICWC MST · WAE DX RTTY |
| **Australia & Oceania** | WIA Remembrance Day · WIA John Moyle Memorial Field Day · WIA Trans-Tasman Low-Band · Harry Angel Memorial 80m Sprint · WIA VHF-UHF Field Day · WIA Ross Hull Memorial · WIA VK Shires · Oceania DX (CW, SSB) · ALARA Contest · NZART Jock White Memorial Field Day · NZART Memorial Contest · NZART Sangster Shield · NZART VHF DX Weekend · NZART VHF Field Day · NZART VHF Low Band · NZART Microwave |
| **North America** | ARRL DX (CW, SSB) · ARRL Sweepstakes (CW, Phone) · ARRL 10 Meter · ARRL 160 Meter · ARRL RTTY Roundup · ARRL International Digital · ARRL Field Day · North American QSO Party (CW, SSB, RTTY) · NCCC Sprint |
| **Asia** | All Asian DX (CW, Phone) · JIDX (CW, SSB) · Asia-Pacific Sprint · Russian DX Contest · Holyland DX |
| **Europe** | 9A DX Contest · WAE DX (CW, SSB) · RSGB IOTA · RSGB Commonwealth (BERU) · YUDX · Worked All Germany (WAG) · SP DX · UBA DX (CW, SSB) · PACC · King of Spain (CW, SSB) · Scandinavian Activity Contest (CW, SSB) · HA DX · EU DX · REF Contest (CW, SSB) · LZ DX |

Several have been checked against real N1MM+ logs and score the same; others are written from the published rules. The
[CHANGELOG](https://github.com/ezypezy22/qsoxchange/blob/main/CHANGELOG.md) says which. **Check the current rules before each
contest**: they change from year to year. Contests whose rules or scoring you want to change can be overridden; see
[Custom contests](Custom-Contests).

The worldwide and ARRL contests need the country file (it downloads by itself).

In the **ARRL 10 Meter** contest anyone works anyone, two DX stations included (from 26.12.29; before, a DX-to-DX contact was
marked invalid).

## Setting up a contest log

**Log ▾ › New log…**, choose **Contest** as the **Type of log**, pick the contest from the **Contest** list, then fill in:

- **Start time** and **your callsign**;
- your **category** (single or multi-operator, power, and so on, as the contest has them) and any **overlay** (WIA contests offer
  Youth, Rookie and YL);
- **what you send**: your zone, state, section, shire, IOTA reference, age, name and number, or whatever the contest's exchange is;
- **time zone**, for contests scored by local time (Remembrance Day's 01:00–06:00 triple points). It defaults to this computer's
  offset on the contest date: change it if your clock is on UTC or you're away from home.
- **Separate serial numbers on each band**: ticked for you when the category needs it (see below), and changeable by hand.

The setup is under **Settings › Log setup** afterwards.

### Serial numbers per band (WIA)

Where the rules restart serial numbers at 001 on each band, choosing that category ticks **Separate serial numbers on each band**:
any multi-operator entry in the VHF-UHF Field Day, multi-two and multi-multi in John Moyle, and multi-multi in Trans-Tasman.
Changing back to a one-series category clears it.

## While you operate

- The check line shows **DUPE**, the points and any **new multiplier** as you type.
- **Dupes** follow each contest's re-work rules: time intervals, time blocks, or a new grid square. A dupe shows how long until the
  station can be worked again ("in 60 mins", counting down), and the log shows a ⏱ countdown beside each such contact.
- **Distance scoring** works from 6, 8 or 10-character Maidenhead locators. See
  [Radial distance scoring](https://github.com/ezypezy22/qsoxchange/blob/main/docs/radial-distance-scoring.md).
- Exchange boxes check what you type: a code that isn't on the contest's list is flagged. For lists such as shires, typing part of a
  code or a name offers matches (arrows choose, Enter/Space/Tab takes one).
- Where the exchange is an NZART branch number, it fills in from your last contact with that station.
- The running score is in the side panel and in [Contest info](Contest-Tools).

## Contests on now and coming up

*New in 26.12.40.* Hear a contest and don't know which? The **Contests** panel, in the side panels of any log, lists:

- **On now**: each contest QSOXchange knows that's running, with the time left, **the exchange to listen for** (RST + CQ zone,
  say) and its modes;
- **Coming up** in the next 7 days, with the start in your time, how long it runs and its exchange.

**Start a log** opens New log on that contest, from its start, and **Rules** opens its rules. New log's **Contest** list has
the same two at the top, and picking a contest starts the log when it does (this running of it, or the next). Choosing
**Contest** as the Type of log starts on one that's on now, if there is one.

**Filters** (from 26.12.41): a **mode** (CW, Phone, RTTY or Digital: a contest with several shows under each), and **where
the contest is from** (Australia & Oceania, Asia, Europe or North America, with the worldwide contests too, as they're open to
it; or the worldwide ones alone). They apply to both lists and are kept on this computer.

It works offline, from when each contest runs: a rule in its file (the third full weekend of December, from 14:00 UTC, say).
A few are set each year, and have that year's date only: Stew Perry and WW Digi. For contests QSOXchange can't log, the panel
links the **WA7BNM Contest Calendar** and the **ARRL Contest Calendar**. It's hidden in the Minimal and POTA views; bring it
back with **＋ Contests**. A [custom contest](Custom-Contests) can say when it runs with a `[[schedule]]` of its own.

## Exchanges at a glance

Some contests take the exchange in one box, typed with spaces:

| Contest | Type it as |
| --- | --- |
| ARRL Sweepstakes | the serial in its box, then `A 72 CT` (precedence, check, section) |
| ARRL Field Day | `3A CT` (class and section) |
| CWops CWT | `BOB 1234` (name and number) |
| NAQP | `TREY CA` (name and state, province or prefix); a name alone from outside North America |
| ALARA Contest | `JENNY YL` (name, and ALARA if a member, otherwise YL or OM) |
| VK Shires | `BU4` from VK, a CQ zone such as `32` from DX |
| K1USN SST, NCCC Sprint | `BOB MA` (name and state or province), `BOB DX` from outside North America; NS has the serial in its box |
| ICWC MST | `BOB` (your name), the serial in its own box |
| EU DX Contest, LZ DX | an EU region (`DE01`) or a Bulgarian district from home stations, an ITU zone such as `59` from everyone else |
| HA DX, Holyland, REF | the home station's county (`BP`), Area (`F15RH`) or department (`75`) in the number box; a serial from anyone else |
| 9A DX Contest | `ZG` (a county's number-plate letters) from 9A, an ITU zone such as `59` from everyone else; send yours the same way |
| RSGB IOTA | `OC-001` (with or without the hyphen), or nothing from a non-island station |
| CQ WW RTTY | `05 MA`: the zone, and a US state or Canadian province after it |
| RSGB Commonwealth | nothing, or `HQ` from a society's headquarters station (the serial goes in its own box) |
| ARRL RTTY Roundup, ARRL 160, Russian DX, WAG, SP DX, UBA DX, PACC, King of Spain | the home station's code (state, section, oblast, DOK, province) in the number box; a serial from anyone else in its box |

## WW Digi DX (CQ WW DIGI)

*New in 26.12.28.* FT4 and FT8 only, on 160, 80, 40, 20, 15 and 10 m, for 24 hours from 12:00 UTC on a
Saturday in late August (check the date at [ww-digi.com](https://ww-digi.com/rules/)). Run WSJT-X or JTDX in its **WW Digi**
contest mode and let it log to QSOXchange (see [WSJT-X and JTDX](WSJT-X-and-JTDX)): each contact comes in with its grid square.

- **Exchange**: your 4-character grid square. Your locator in the log setup can be 6 characters; the contest uses its first 4.
- **Points**: 1, plus 1 for each 3000 km between the centres of the two grid squares (5541 km is 2 points; the most is 7).
- **Multipliers**: each grid field (the first two letters, such as QF or PM) on each band.
- **Dupes**: each station once per band, FT4 or FT8.
- **Score**: all the points times all the multipliers. The Cabrillo file (`WW-DIGI`) is due within 48 hours, uploaded at
  ww-digi.com.

## 9A DX Contest

*New in 26.12.40.* The Croatian DX Contest, on the third full weekend of December, from 14:00 UTC on the Saturday for 24
hours. CW and SSB on 160 to 10 m; anyone works anyone, each station once per band and mode.

- **Exchange**: RS(T) and, from outside Croatia, your **ITU zone** (59 from VK2, say); a 9A station sends its **county**, as the
  letters on its number plates (ZG for Zagreb, ST for Split). The county is checked against the 34 in the rules.
- **Points**, for a station outside 9A: a 9A station 10 on 160 to 40 m and 6 on 20 to 10 m; another continent 6 and 3; your own
  continent, your own country included, 2 and 1. For a 9A station: another 9A station 1; Europe 4 on 160 and 80 m, 2 higher;
  outside Europe 10 on 160 and 80 m, 8 on 40 m, 6 higher. Every contact from 23:00 to 04:59 UTC scores **2 more**.
- **Multipliers**, on each band and mode: the counties, the ITU zones (a 9A station's from the country file) and the DXCC and
  WAE countries.
- **Score**: all the points times all the multipliers. The Cabrillo file (`9A-DX`, named yourcall.log) is due within 48 hours,
  uploaded at [9adx-contest.com](https://9adx-contest.com/); a winner's log needs each contact's exact frequency, from CAT.

## Contests added in 26.12.40

Written from each sponsor's current rules, each with a test of its scoring:

- **K1USN SST** (Mondays 0000Z and Fridays 2000Z, up to 20 wpm) and **ICWC MST** (Mondays 1300Z and 1900Z, Tuesdays 0300Z, 20 to
  25 wpm): an hour of CW. SST: name and state or DX, states, provinces and countries as multipliers. MST: name and serial, each
  callsign a multiplier.
- **NCCC Sprint** (Fridays 0230Z, 30 minutes): serial, name and location, NAQP's multipliers on each band. Its rule that you move
  1 kHz after each contact isn't checked.
- **HA DX** (January), **EU DX** (February), **REF Contest** CW (January) and SSB (February), **Holyland** (April) and **LZ DX**
  (November): a home station's county, region, department, Area or district; everyone else a serial number or ITU zone. The
  REF's published rules don't give a French station's points with other French stations: check them if you're in France.
- **WAE DX RTTY** (November): unlike CW and SSB everyone works everyone, call areas (W1, VK3, JA6...) count as multipliers, and
  QTCs go either way between continents.

**Oceania DX** is scored from 26.12.40 as its rules have it: points by band (20 on 160 m, 10 on 80 m, 5 on 40 m, 1 on 20 m, 2 on
15 m, 3 on 10 m), WPX prefixes on each band as multipliers, from 0600 UTC. A real N1MM+ log scores exactly as N1MM+ scored it.

## Contests added in 26.12.28

CQ WW RTTY, CQ WPX RTTY, ARRL RTTY Roundup, ARRL International Digital, ARRL 160 Meter, Russian DX, Stew Perry, RSGB
Commonwealth, Asia-Pacific Sprint, WIA Ross Hull, WAG, SP DX, UBA DX, PACC and King of Spain are written from each sponsor's
current rules. A few rules can't be worked out from your own log, and the log checkers apply them:

- **Stew Perry**: the extra points for working a low-power or QRP station.
- **UBA DX**: the bonus for stations outside Belgium.
- **RSGB Commonwealth**: the latitude factor set each year for stations in the southern hemisphere.
- **WIA Ross Hull**: the score shown is the best 7 days; a 2-day entry takes its best 2 days instead.

## Contests added in 26.12.33

- **North American QSO Party (NAQP)**, CW, SSB and RTTY: 12 hours; 1 point a contact; states (Alaska and Hawaii too), DC,
  Canadian provinces and the other North American countries as multipliers on each band. Every contact has a North American
  station in it (Hawaii counts); from outside North America you send your name only.
- **Scandinavian Activity Contest (SAC)**, CW and SSB: Scandinavian stations score 2 for Europe and 3 beyond, with DXCC countries
  as multipliers; everyone else scores for Scandinavian stations (1, or 3 on 80 and 40 m from outside Europe), with their call
  areas as multipliers (SM3, SK3 and 7S3 are one; LA/G3XYZ is LA0).
- **ALARA Contest**: 5 points for an ALARA member, 4 for another YL and (for a YL) 3 for an OM; OMs work YLs only; CW double; no
  multipliers; a station again after more than an hour. ALARA asks for the log in Word or Excel, not Cabrillo.
- **International FT Challenge**: the December FT4 and FT8 contest that replaced the FT Roundup: grid square exchange, 1 point
  plus 1 for each 3000 km, grid fields as multipliers on each band.

### Time on the air

Where the rules limit how long a single operator may be on the air, **Contest info** shows the time used against it ("7h 40m of
10h on the air"), amber near the limit and red past it: NAQP 10 of 12 hours, ARRL 10 Meter 36 of 48, Sweepstakes, RTTY Roundup,
ARRL Digital and the FT Challenge 24 of 30, CQ WPX RTTY 30 of 48 (breaks of an hour), Stew Perry 14 of 24.

### Assisted or not

If the log setup's **Assisted** category says **NON-ASSISTED**, the DX cluster panel and the band spectrum remind you that using
spots makes it an assisted entry.

## The generic contest

From 26.12.36, a new log no longer offers the generic contest. Logs made with it before still open and work as below.

For events that aren't in the list (QRP hours, a sprint whose exchange is the temperature): name it, set its length and bands, and
choose the exchange: nothing, a serial, a grid locator, or a text field. RST is optional. Nothing is a dupe and nothing is scored;
the side panel counts contacts, and Cabrillo lists that count as the claimed score.

## See also

- [Contest tools](Contest-Tools): Contest info, rate graph, Cabrillo, score sheets, QTCs
- [VK Shires and NZART contests](VK-Shires-and-NZART)
- [Keyer](Keyer): CQ, exchange and TU messages on the F-keys
- [Shared logging](Shared-Logging): multi-operator stations
