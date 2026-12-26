# Rotator

## Connecting

The **Rotator** tab of **Settings…** in the title bar connects to:

- **A controller on a USB or serial port (Hamlib)**: QSOXchange runs Hamlib's `rotctld` (included in the Windows installer). Choose
  **Other…** to enter a network address and port, such as `10.43.10.235:10010`, for a controller on a serial server (a Lantronix
  XPort, for one). Most of these take one connection at a time.
- **A rotctld already running**.
- **PstRotator**, over UDP (port 12000 unless you've changed it). Turn on **Setup › UDP Control** in PstRotator.

Also set:

- **Beamwidth**: drawn as a wedge on the compass (0 for just the needle).
- **Travel**: 0 to 360° unless your rotator goes further, such as 0 to 450° for one that overlaps north.
- **Presets**: up to a few named headings, shown as buttons on the tile (**Add preset**).

## The Rotator tile

In the **Advanced** view. It shows where the antenna points on a compass.

- **Click the compass** to turn there.
- **SP** and **LP**: turn to the call on the entry line by the short or long path. The one sent lights up.
- **Type a heading** and press Enter; **Stop** stops it.
- **180°** turns round from where it's pointing (or going). **↺** and **↻** beside it choose the direction. A turn that would pass
  either end of the travel isn't sent.
- **Presets**: buttons you name and give a heading, for directions you use often or where to park.
- **The sun**: a marker at its bearing while it's up, and **☀** turns the antenna to it.

## From elsewhere

- **Right-click** a spot or a contact: **Turn rotator to…**.
- **Alt-click** on the [world map](World-Map) turns there, and the map draws where the beam points.

## Keys

As in N1MM+. On a Mac, Alt is the Option key.

| Key | Does |
| --- | --- |
| Alt+J | Turn to the call on the entry line, short path |
| Alt+L | Turn to it by the long path |
| Ctrl+Alt+J | Stop |
| Alt+T | Short path; press again to switch between long and short |
| Shift+Alt+T | Long path |

## Troubleshooting PstRotator

**The antenna turns, but the tile says PstRotator isn't answering** (and shows the heading last sent, marked *sent*): headings are
getting through, but PstRotator's answer about where it points isn't coming back. PstRotator answers on the **next UDP port up**
(12001, for 12000), so allow that port, or QSOXchange, through the firewall on the computer running QSOXchange. Check, too, that
the address in **Settings › Rotator** is PstRotator's computer in full (four numbers, such as `192.168.1.20`), or `127.0.0.1`
on the same computer.

**The compass lags a turn and catches up only when it stops:** fixed in 26.12.41. QSOXchange read an answer PstRotator sent
late as the answer to its next question, so the compass fell further behind as the antenna turned. Update, and it follows the
turn. If it still lags, or you connect through Hamlib or rotctld, send **About › Copy diagnostics report** taken just after a turn.

