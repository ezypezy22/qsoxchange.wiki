# DX cluster and spots

## Connecting

**Settings › DX cluster** chooses a cluster from a list: the HRD cluster (WA9PIE, `hrd.wa9pie.net:8000`), which is the default, or
the VK5GR cluster in Australia (`gate.vk5gr.id.au:7300`, from 26.12.23). **Add my own cluster…** adds any other
node, and **Remove** takes one off. It logs in with your callsign.

If you also use another program on the same cluster, log in to one of them with an SSID such as `VK2YI-1`: a cluster allows one
connection per login, and the newer one knocks the older one off. QSOXchange says when this happens, and stops reconnecting rather
than knocking the other program off in turn.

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
  path), **Work**, **Post … in chat** (with the chat on: it goes to the chat's DX room; *new in 26.12.25*), and
  **Turn rotator to…**.
- **↻** asks the cluster for its recent spots again (`sh/dx`), when the list looks stale.
- **The cog** opens the cluster settings.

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

## When you're spotted

A spot of your own callsign (a portable suffix counts) shows as a red row that flashes for five minutes in the DX cluster tile, and
in Contest info. In the Minimal view it's a red **SPOTTED** alert in the corner. If QSOXchange isn't in front, you get a
notification. **Settings › DX cluster › Test the alert** shows it with a made-up spot.

## Reverse Beacon Network and PSK Reporter

Turn these on in **Settings › DX cluster** to see who hears you:

- **RBN**: skimmers hearing your CW and RTTY, over a live connection.
- **PSK Reporter**: stations hearing your FT8, FT4 and other digital signals, checked every five minutes.

They appear on the [world map](World-Map) (the **Heard** layer and the **Heard chart**).

## Spots are kept

Spots are kept for six hours (up to 8000) for the world map's time slider. The band spectrum shows the last 30 minutes.

## See also

- [Band spectrum](Band-Spectrum) and [World map](World-Map): the same spots, drawn.
- [Conditions and DXpeditions](Conditions-and-DXpeditions): DXpedition spots and the ticker.
