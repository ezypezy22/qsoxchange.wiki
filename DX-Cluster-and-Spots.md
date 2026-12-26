# DX cluster and spots

## Connecting

**Settings › DX cluster** chooses a cluster from a list: the HRD cluster (WA9PIE, `hrd.wa9pie.net:8000`), which is the default, or
the VK5GR cluster in Australia (`gate.vk5gr.id.au:7300`, from 26.12.23). **Add my own cluster…** adds any other
node, and **Remove** takes one off. It logs in with your callsign.

If you also use another program on the same cluster, log in to one of them with an SSID such as `VK2YI-1`: a cluster allows one
connection per login, and the newer one knocks the older one off. QSOXchange says when this happens, and stops reconnecting rather
than knocking the other program off in turn. From 26.12.41 (thanks to Morgan, KQ4WLR) it also offers **Log in as VK2YI-1 here**:
one click keeps that name and logs in with it (VK2YI-1 becomes VK2YI-2, and so on). Who hears you on the Reverse Beacon Network
and PSK Reporter still goes by your callsign, without the -1. A [field computer](Field-Computers#the-dx-cluster) takes a -1 name
by itself when it pairs.

**Settings › Connections** lists when the cluster (and RBN, PSK Reporter and chat) connected, dropped or were refused, and why.

## The DX cluster tile

The tile is in general logs and, from 26.12.30, contest logs too, for search and pounce: click a spot to fill in its call and go to
its frequency.

**Who spotted it, the mode and the time** (from 26.12.32): when the tile is wide, popped out into its own window or with the side
column dragged wider, each spot has **Mode**, **Time** (UTC) and **Spotter** columns. In the side column, **Details** (beside the
time frame) adds a small second line under each spot with them and the spot's comment; it's off to start with, and remembered. The
mode is QSOXchange's best guess: a mode the comment names, FT8 or FT4 on their usual frequencies, otherwise the band plan.
Hovering over a spot shows everything. Popped out, the window opens wide enough for headings over each column and the spot's
comment in a column of its own (26.12.33).

The **DXpeditions** panel is in contest logs too, from 26.12.33.

In a general log, the tile shows spots of countries you've **never worked**, or, if you choose, also countries **new on the spotted
band**, only DXpeditions, or **All spots** (every spot, with new countries marked **ATNO**, new bands marked with the band, and
DXpeditions highlighted; *new in 26.12.26*), from the last 10 minutes to 2 hours.

- **Click** a spot to put the call, band and mode on the entry line (and tune the radio there).
- **Right-click** for **Look up** (a card with QRZ.com's details, and the distance and beam headings from your grid, short and long
  path), **Work**, **Post … in chat** (with the chat on: it goes to the chat's DX room; *new in 26.12.25*),
  **Turn rotator to…**, and (from 26.12.39) **Chase** the call or its country, on any band, for your
  [chase list](General-Logging-and-DXCC#the-side-panel). The Chase panel can narrow the bands.
- **↻** asks the cluster for its recent spots again (`sh/dx`), when the list looks stale.
- **The cog** opens the cluster settings.

### In the middle

From 26.12.39, **⇤** in the tile's heading moves it beside the log, sharing the middle with it equally, and **⇥** moves it back to
the side panels. Its grip moves it up or down like the log's, and dragging its edge next to the log makes it taller or shorter
(double-click the edge to share equally again). Where it is, and its height, are kept. In a contest log it's among the
[panels under the log](Contest-Tools#panels-under-the-log).

### What each spot is worth

> **New in 26.12.36.**

Every spot is judged for every reason to work it: on your **chase list**, a **new country**, new on its **band**, new on its
**mode**, not yet confirmed on that band, confirmed by card but not LoTW, or a new unit for an award (a CQ zone, WPX prefix,
continent, DX Marathon country or zone, or a WIA award). What's needed is judged across every log in your database. The tile tags
each spot with its best reason; point at a spot to see them all, with the beam heading and distance.

**Who's hearing it:** with RBN turned on, each spot shows how many Reverse Beacon Network skimmers heard the station on its band in
the last 10 minutes, in green when one is on your continent. Its tooltip says which was strongest and where ("heard by 6 skimmers,
best 24 dB by JA1XYZ (AS), 2 on your continent"). A CW or RTTY spot no skimmer has heard says so.

### Needed-station alerts

A **NEEDED** alert pops up when a station you need is spotted, or decoded in WSJT-X: a new country, and, if ticked in **Settings ›
DX cluster**, a country new on its band or mode, still unconfirmed, not on LoTW, or a new award unit. It says why, and has a
**Turn** button for the rotator. A station on your chase list alerts too. In a contest log only new countries alert, and there are
none in a non-assisted entry. From 26.12.37, a park or summit log has no NEEDED alerts, as you're running stations there, not
hunting them; chase-list stations still alert.

Alerts wait while you're busy: while you're transmitting (so no chirp goes out on the air), and while a call is on the entry line,
unless it's a new country or a chased station. The one kept back shows when you're done, if it's still fresh.

**The chirp:** the bell in the DX cluster tile turns a chirp on and off. It sounds for each new spot the list shows with its filter
(New, Band, DXped or All), at most every couple of seconds, and a brighter two-note chirp for a needed or chased station.

### Filters

Choose which **bands** (including a Microwave group, or HF only) and **modes** (CW, Phone, Digital) to show. Filtered spots are
hidden from the tile, the [band spectrum](Band-Spectrum) and the DXpedition alerts. Your own callsign is always shown.

## Spotting a station

- **Alt+P**, or **Spot** on the entry line: the spot box opens with the call and frequency filled in and the cursor in the comment.
  Write one (or keep what's there) and press Enter.
- **Spot…** in the DX cluster tile: type a callsign, a frequency (kHz or MHz: `14195` or `14.195`) and a comment of up to 30
  characters. It shows the line the cluster will get; a second click sends it.
- **From the log**: right-click a contact › **Spot … on the cluster…**. It warns if the contact was more than two hours ago.

A spot is sent only while the cluster is connected.

### Spotting a park or summit activator

> **New in 26.12.41.**

In any log, tick **POTA/SOTA activation** in the spot box and type the park or summit the station is at (`US-0034`, `VKFF-0195`,
`AUS-0133`, `W4C/CM-001`). The park's name shows under it, to check it's the one meant.

- The cluster spot starts with it (`DX 14285.0 W4EEE POTA US-0034 SSB`), as hunters filter for.
- A **POTA** park is spotted on pota.app too, and a **VKFF** park on ParksnPeaks (with your user ID and API key in **Settings ›
  Integrations › ParksnPeaks**), with you as the spotter. Give the mode for these; it starts as the entry line's or the contact's.
- A **SOTA** summit or an **AUSParks** park goes to the cluster only: SOTAwatch and AUSParks take spots only signed in to their own
  websites.
- With no cluster connected, a POTA or VKFF spot still goes to its site. Each place is tried on its own, and what went where, or
  didn't, is said.

The box starts ticked, with the park filled in, when QSOXchange already knows it: a park spot you clicked, or a park found in the
spots for the call (see [Hunting parks](Park-Activations#hunting-parks)), or a hunter's or chaser's contact spotted from the log.

## When you're spotted

A spot of your own callsign (a portable suffix counts) shows as a red row that flashes for five minutes in the DX cluster tile, and
in Contest info. In the Minimal view it's a red **SPOTTED** alert in the corner. If QSOXchange isn't in front, you get a
notification. **Settings › DX cluster › Test the alert** shows it with a made-up spot.

## Reverse Beacon Network and PSK Reporter

Turn these on in **Settings › DX cluster** to see who hears you:

- **RBN**: skimmers hearing your CW and RTTY, over a live connection. From 26.12.36 every station's skimmer spots are kept for a
  quarter of an hour, not just yours, for the skimmer counts on spots.
- **PSK Reporter**: stations hearing your FT8, FT4 and other digital signals, checked every five minutes.

They appear on the [world map](World-Map) (the **Heard** layer and the **Heard chart**).

## Spots are kept

Spots are kept for six hours (up to 8000) for the world map's time slider. The band spectrum shows the last 30 minutes.

## See also

- [Band spectrum](Band-Spectrum) and [World map](World-Map): the same spots, drawn.
- [Conditions and DXpeditions](Conditions-and-DXpeditions): DXpedition spots and the ticker.
