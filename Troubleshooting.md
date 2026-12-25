# Troubleshooting

## Asking for help

**About › Copy diagnostics report** (or **Save as a file…**) gathers what's needed to help you: the version and system, the database
and log, the state of every connection (radio, rotator, WSJT-X, DX cluster, RBN, PSK Reporter), the connection log, QSOXchange's
recent messages and any crash (with how long start-up took, `start-up: ready after … ms`, for a slow start), and your settings
**with every password, key and token left out**.

From 26.12.41 it leaves out more, so a report can be posted in an issue without a second look (thanks to Morgan, KQ4WLR):

- your name, email, street address, city and postcode show as "(set, not shown)", and are hidden wherever else they turn up on
  their own (a postcode of 2026 is hidden, the year in a date isn't);
- your user name in folder paths shows as `~` (`C:\Users\ana\…` becomes `~\…`);
- a password, key or token is hidden anywhere in the report, such as in an error a service sent back quoting what it was sent,
  and so is any value given to a secret-named part of a web address (`?password=…`).

Your callsign, grid square, state and country stay in, as they help sort out problems. A computer set up for
[field computers](Field-Computers#asking-for-help) has an **Other devices** section too, with no keys in it.

Paste it into a [new issue](https://github.com/ezypezy22/qsoxchange/issues/new) with what you were doing and what you saw. From
26.12.39, **About › Report a problem or suggest an idea** opens a new issue in your browser.

**Settings › Connections** lists when each online connection connected, dropped or was refused, and why.

## Radio

| Problem | Try |
| --- | --- |
| The radio doesn't answer (Hamlib) | Set the baud rate to match the radio's CAT or CI-V USB setting. Check the model, and for Icom the CI-V address (Extra rigctld options: `--set-conf=civaddr=0xA2`). |
| Can't open the serial port (Linux) | Add yourself to the `dialout` group and log out and in. |
| Can't open the serial port (any) | Close other programs using the port. Only one program can use a serial port at a time; use FLRig or a shared `rigctld` if you need several. |
| No Hamlib on macOS | `brew install hamlib`. |
| FlexRadio not found | Check it's on the same network. On a Mac, allow QSOXchange under System Settings › Privacy & Security › Local Network. |
| FlexRadio connected but nothing follows | Open a slice in SmartSDR (or another client): QSOXchange follows the transmit slice. |
| TCI doesn't connect | Turn the TCI server on in the SDR program and check the port. |

## Keyer

| Problem | Try |
| --- | --- |
| Voice messages don't key the radio | Tick **Key the radio (PTT) through its connection** with a radio connected, or use the radio's VOX. |
| Voice messages are silent on air | Choose the right sound output (the radio's USB audio), and check the radio is set to take audio from USB. |
| CW doesn't send | FLRig needs version 1.4 or later with its CW keyer set up; Hamlib needs a radio whose keyer Hamlib can send to. Or use a WinKeyer. |

## DX cluster

| Problem | Try |
| --- | --- |
| "Another program logged in as … and replaced this connection" | Another program uses the same login. Log one of them in with an SSID such as `VK2YI-1` (Settings › DX cluster). |
| The login is refused | QSOXchange tries again after five minutes. Check your callsign in Settings › DX cluster. |
| Spots look stale | Press **↻** on the DX cluster tile. |
| No spots at all | Check the band and mode filters in Settings › DX cluster, and in a general log, whether you've chosen to see only countries you need. |

## WSJT-X

The light by the clock is red or grey: open **Settings › WSJT-X** and match the port to WSJT-X's UDP Server (usually 2237). If
JTAlert or GridTracker also listen, use a multicast address such as `224.0.0.1` in both.

## Online logbooks

| Problem | Try |
| --- | --- |
| Club Log refuses the token | Make a new token on clublog.org (Settings › API) and **Test token**. |
| "Fetch again tomorrow" from Club Log | Club Log allows 500 requests a day; QSOXchange keeps 50 back for sending contacts. |
| LoTW upload fails | Check TQSL is installed, the Station Location name matches, and (for uploading as you log) the certificate has no password. |
| A big LoTW fetch takes a while | A first fetch of thousands of contacts can take LoTW several minutes to prepare. |
| QRZ lookups give only a name and country | Grid and city need a QRZ.com XML subscription. |

## The app

| Problem | Try |
| --- | --- |
| A black or white window on macOS | Big Sur (11.0) or later is needed. |
| macOS says the app can't be opened | Right-click it and choose **Open** the first time. |
| The panels are in a muddle | **About › Reset panel layout**. |
| A custom contest is missing | Its file has a mistake: the start screen lists it. See [Custom contests](Custom-Contests). |
| Something went wrong with the log | Your hourly [backups](Your-Data-and-Backups) are in the Backups folder beside your database. |
