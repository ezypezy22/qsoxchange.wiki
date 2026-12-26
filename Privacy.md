# QSOXchange privacy policy

*Last updated 26 December 2026*

QSOXchange is a logging program for amateur radio. It runs on your own computer, and your logs stay there.
**QSOXchange has no advertising, no analytics and no tracking, and nothing about you is sold or shared.** The developer
receives nothing from your copy of QSOXchange, except what you send through QSOXchange's chat, or send yourself, such as
a bug report.

## What's kept on your computer

- **Your logs**: in a database in your Documents folder (`Documents\QSOXchange`), with backups beside it.
- **Your settings**: in QSOXchange's settings folder. This includes the passwords and keys you enter for online services
  (below). The settings file can be read only by your own account on the computer.
- **A diagnostics log**: messages and any crash, kept on your computer. **About › Copy diagnostics report** puts them
  together if you need help. Passwords and keys are left out, and so are your name, email, street address, city and postcode,
  and your user name in folder paths. The report goes nowhere unless you send it yourself.
- **Your last known position**: when a new park or summit log, or **Locate**, finds where you are (to fill in your grid
  locator), the position is kept on your computer for three hours, so the next log can use it. QSOXchange doesn't send it
  anywhere; it becomes the grid locator in your log, which goes where your contacts go. Finding the position uses your
  computer's own location service (or a GPS you plug in), which works under your system's own privacy settings and policy.

## What's sent, and only when you use it

QSOXchange connects to these services only when you turn them on, or use the feature that needs them.

| Service | What QSOXchange sends |
| --- | --- |
| **QRZ.com** (callsign lookups) | Your QRZ.com username and password, and the callsigns you look up |
| **QRZ Logbook** | Your Logbook API key and the contacts you upload. Confirmations are fetched back. |
| **Club Log** | Your Club Log login and the contacts you upload |
| **LoTW** (ARRL) | Contacts are signed and uploaded by ARRL's TQSL program on your computer. Your LoTW username and password fetch your confirmations. |
| **eQSL** | Your eQSL username and password and the contacts you upload. Your eQSL inbox is fetched. |
| **POTA** (pota.app) | Spot me sends your callsign, park, frequency, mode and comment, which are published as a spot. Spotting another activator at a POTA park (from 26.12.41) sends their callsign, park, frequency, mode and comment, with your callsign as the spotter. Park spots and the park list are downloaded. |
| **ParksnPeaks** | Your ParksnPeaks user ID and API key, and your spots, of yourself or another activator (callsign, park, frequency, mode, comment, and you as the spotter). Park spots and the VKFF park list are downloaded. |
| **DX cluster** (the node you choose) | Your callsign, to log in. Spots you send are published to the cluster. |
| **Reverse Beacon Network and PSK Reporter** | Your callsign, to find who is hearing you |
| **Microsoft OneDrive** or **Dropbox** (cloud backups, from 26.12.38) | Your database backups, uploaded to QSOXchange's own folder in your own account. You sign in on the provider's own page; QSOXchange keeps only the sign-in it's given, in a file on your computer that only you can read, and never sees your password. It can reach only its own folder. Disconnecting removes the sign-in from your computer. |
| **QSOXchange chat** (chat.vk2yi.com, run by the developer) | See below |

Each of these services handles what it receives under its own privacy policy.

QSOXchange also downloads public information, without sending anything about you:

- the country file (country-files.com) and MASTER.SCP (supercheckpartial.com);
- AUSParks' park list (ausparks.com), from 26.12.41;
- contest code lists;
- DXpedition lists (NG3K);
- propagation conditions (HamQSL) and aurora forecasts (NOAA);
- map pictures (OpenStreetMap and Esri), which show which part of the map you're viewing;
- outside the Microsoft Store, new versions from GitHub.

**Shared logging**, for a multi-operator station, connects your own computers to each other on your local network.

**Field computers** (from 26.12.41) connect a laptop you log on in the field to your own main logger, on your local network or
your own VPN, to send it your contacts and keep your park lists, country file and MASTER.SCP the same on both. Nothing goes
anywhere else. The connection is encrypted, and each computer proves it's the one you paired, with a key made on that computer
that never leaves it. See [Field computers](Field-Computers#security).

## QSOXchange chat

Chat is optional and run by the developer. Using it sends:

- your callsign;
- a key that identifies your copy of QSOXchange. The server keeps only a fingerprint of the key, not the key itself;
- your online status;
- your messages.

What's kept:

- **Room messages:** the last 200 in each room, so newcomers see the recent conversation. The server's operator can read
  them, including those in locked rooms.
- **Private messages:** these go only to the two stations. The server holds the last 50 between each pair in memory only,
  never writes them to disk, and loses them when it restarts.

New callsigns are approved by the operator before they can chat.

## Copies from the Microsoft Store

The Microsoft Store delivers and updates QSOXchange. Microsoft's handling of your information is described in the
[Microsoft Privacy Statement](https://privacy.microsoft.com/privacystatement).

## Children

QSOXchange is made for licensed radio amateurs, and isn't directed at children.

## Changes and contact

If this policy changes, the new version will be posted here with a new date. Questions can be asked on
[QSOXchange's GitHub issues](https://github.com/ezypezy22/qsoxchange/issues).
