# Settings

**Settings…** in the title bar has a tab for each part. The station details from the [setup guide](Getting-Started#the-setup-guide)
are kept here too; **About › Run the setup guide…** goes through it again.

| Tab | What's there |
| --- | --- |
| **Radio**, **Rotator**, **Antenna** | The radio, rotator and motorised antenna, each with its own **Connect** (Settings stays open). See [Radio control](Radio-Control), [Rotator](Rotator) and [Antenna](Antenna). Before 26.12.27, separate windows. |
| **Log setup** | The open log's setup: contest, start, callsign, category, what you send. See [Contests](Contests). |
| **Integrations** | **QRZ.com** (lookups and the QRZ Logbook), **Club Log**, **LoTW**, **eQSL**, and **ParksnPeaks** (for spotting yourself on a VKFF activation). See [Online logbooks and confirmations](Online-Logbooks-and-Confirmations) and [Park activations](Park-Activations). |
| **Confirmations** | Fetching confirmations by itself, and reading them from an ADIF file. |
| **DX cluster** | The cluster and login, spot filters (bands, modes, time), your own-spot alert and **Test the alert**, which needed stations alert (new on a band or mode, unconfirmed, not on LoTW, award units), the Reverse Beacon Network and PSK Reporter. See [DX cluster and spots](DX-Cluster-and-Spots). |
| **Chat** | The chat server, turning chat, its notifications and its ping on and off. See [Chat](Chat). |
| **WSJT-X** | Listening for WSJT-X and JTDX. See [WSJT-X and JTDX](WSJT-X-and-JTDX). |
| **Backups** | **Back up now**, how many to keep, where, and the newest backup's time; and folders for ADIF backups as you log. See [Your data and backups](Your-Data-and-Backups). |
| **Country file** | The cty.csv country file: when it was downloaded, and **Download**. |
| **Check partial** | MASTER.SCP for Super Check Partial: **Download latest**, or import your own file. |
| **Code and park lists** | Code lists contests check against, such as the WIA's VK Shires list (see [VK Shires](VK-Shires-and-NZART#the-shire-list)), and, from 26.12.41, the POTA, VKFF and AUSParks park lists with **Download now** (see [The park lists](Park-Activations#the-park-lists)), and loading a newer AUSParks list from a file (see [AUSParks](Park-Activations#ausparks)). |
| **Other devices** | From 26.12.41: this computer as a main logger that field computers send their logs to, or as a field computer; pairing, the paired computers, **Check the connection**, the hand-off history, and pairing and sending with files. See [Field computers](Field-Computers). |
| **Connections** | When the DX cluster, RBN, PSK Reporter and chat connected, dropped or were refused, and why. **Copy** puts it on the clipboard. |

The country file and MASTER.SCP download by themselves at start-up when missing or more than a week old, and the VK Shires list
when missing. The park lists download weekly at start-up once they're on the computer, or while you have a park log.

## Elsewhere

- **Keyer** is a tab of Settings: see [Keyer](Keyer).
- **About** in the title bar: version and licence, updates, **Open my database when QSOXchange starts**, **Reset panel layout**, **Run the setup
  guide…** and **Copy diagnostics report**.

## Where settings are kept

| Platform | Folder |
| --- | --- |
| Windows | `%APPDATA%\com.qsoxchange.app\` |
| macOS | `~/Library/Application Support/com.qsoxchange.app/` |
| Linux | `~/.config/com.qsoxchange.app/` |

It holds `settings.json` (readable only by you, as it holds your passwords and tokens), the country file, MASTER.SCP, code lists,
voice keyer recordings, custom `contests`, and `qsoxchange.log` and `crash.log`. A settings file that can't be read is kept as
`settings.json.bad` rather than written over.
