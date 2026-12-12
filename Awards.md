# Awards

> **New in the release after 26.12.22.** If you don't see **Awards** in the title bar, update QSOXchange.

**Awards** in the title bar shows how far along you are with each award, worked out from your log, and lists what to claim. It
works in a general log (contest logs don't record each contact's country). In a narrow window it's under **More ▾**.

## The awards

| Award | Sponsor | What counts | Levels |
| --- | --- | --- | --- |
| **DXCC** | ARRL | current DXCC entities | 100, then 150, 200, 250, 275, 300 and every 5 after, Honor Roll, #1 Honor Roll |
| **CQ WAZ** | CQ | the 40 CQ zones | 40 |
| **Worked All Continents** | IARU | North and South America, Europe, Africa, Asia, Oceania | 6 |
| **CQ WPX** | CQ | callsign prefixes (VK3, JA1…) | 400 mixed, 300 for Phone, CW or Data, then every 50 to 1000, and every 100 after |
| **Worked All States** | ARRL | the 50 US states | 50 |
| **IOTA** | IOTA | island groups (OC-001…) | 100, then every 100 to 700, and 750 |
| **DX Marathon** | CQ | countries and CQ zones *worked* in one calendar year | a score, no levels |
| **VUCC** | ARRL | 4-character grid squares, on each band from 6 m to 10 GHz | 100 on 6 m and 2 m, 50 on 1.25 m and 70 cm, 25 on 33 cm and 23 cm, 10 above |
| **Grid squares** | a report | grid squares on HF, 6 m, 2 m and 70 cm | none |
| **POTA parks hunted** | POTA | parks *worked* (see [Hunting parks](Park-Activations#hunting-parks)) | 10, 25, 50, 100, then every 100 to 500, 750, 1000 |
| **WWFF references hunted** | WWFF | references *worked* | 10 (VKFF), 44, 100, then every 100 to 500, 1000 |

The levels are QSOXchange's reading of each sponsor's rules. **Check the sponsor's current rules before you apply**; the **Rules**
link on each award opens them.

## The window

**Down the left**, a card for each award: a bar to the next level (solid for confirmed, faint for worked), and the counts.

**On the right**, for the award you pick:

- **Mode** boxes (Mixed, Phone, CW, Data) with confirmed / worked in each. VUCC has **band** boxes instead, as it's counted on each
  band.
- **How far to go**: how many more confirmed for the award or its next endorsement.
- **Progress**: every zone, state, continent, country, prefix or grid square, by band. **W** is worked, **✓** confirmed. Click a
  band's heading to pick it. Point at a name for the first contact that worked it.
- **Filters**: search; show everything, what's not confirmed, what's worked but not confirmed, or what's not worked; one mode (FT8,
  say); one band.
- **Year and continent**: **All years** or one year, and **All continents** or one. Everything in the window then counts only the
  contacts made in that year, or with stations on that continent: the cards down the left, the mode boxes, the grid and the claim
  list. The line above the grid says what it's limited to ("3 more confirmed for the award (100) with Europe, in 2025"). Handy for
  seeing what you worked this year, or which countries in Africa you still need. *New in the release after 26.12.23.*
- **Claim list**: each confirmed one with the first contact that confirms it (on the band chosen, if any) and how it's confirmed.
  **Copy as CSV** puts it on the clipboard for a spreadsheet or an application.
- **More DXCC…** (DXCC only) opens the DXCC window, with the DXCC Challenge, 5-Band DXCC and countries over time. See
  [General logging and DXCC](General-Logging-and-DXCC#award-progress).

### What counts as confirmed

Each award starts with the confirmations its sponsor accepts: **LoTW** and **QSL cards** for most, **QSL cards** for IOTA. Tick
**eQSL** or **QRZ.com** to count those as well (or untick one); QSOXchange remembers your choice for each award. The DX Marathon
counts every contact worked, so it has no ticks.

Confirmations come from [your online logbooks](Online-Logbooks-and-Confirmations) and the QSL status in each contact.

## Where the details come from

| Award | Uses |
| --- | --- |
| DXCC, WAC | the contact's DXCC country, from the country file |
| CQ WAZ | the contact's own CQ zone if it has one (from an import), otherwise its call's prefix in the country file: VK6 is zone 29, the rest of VK zone 30 |
| CQ WPX | the callsign |
| VUCC, Grid squares | the received grid locator |
| Worked All States | the contact's **State**; Alaska and Hawaii count by their DXCC entity, and Washington DC counts for Maryland |
| IOTA | the contact's **IOTA** reference |
| DX Marathon | the DXCC country and CQ zone, for contacts in the year you choose (beside the filters; it can't be **All years**) |

### State and IOTA

WAS and IOTA only count contacts that carry a state or IOTA reference. They get one:

- **from an ADIF import**: DXKeeper and most other loggers write `STATE` and `IOTA`;
- **when logged**: with QRZ.com lookups turned on (Settings › Integrations), a contact keeps QRZ.com's state for the call;
- **by hand**: double-click a contact in the log, and type its **State** (a code such as CT) or **IOTA** reference (OC-001; `oc1`
  and `OC001` work too). **Look up on QRZ** in that window fills a blank state. Clear a box to remove it.

They go out in ADIF exports.

## Things to know

- **VUCC** counts contacts made from within one 200 km circle, and **WAS** from near one place. QSOXchange doesn't check where
  *you* were yet.
- **The DX Marathon** counts a few countries beyond DXCC's list; QSOXchange counts only DXCC entities so far.
- **One log**: the awards count the general log that's open. If you keep contacts in more than one log, or under more than one
  callsign, see [what's planned](https://github.com/ezypezy22/qsoxchange/blob/main/docs/awards-and-callsigns.md).
