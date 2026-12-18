# Installing and updating

## Download

Installers for each platform are on the [Releases page](https://github.com/ezypezy22/qsoxchange/releases): take the newest.

| Platform | What to download | Notes |
| --- | --- | --- |
| Windows | `QSOXchange_<version>_x64-setup.exe` | Includes Hamlib's `rigctld` and `rotctld` for radio and rotator control. |
| macOS | `QSOXchange_<version>_aarch64.dmg` (or a universal `.dmg`) | Big Sur (11.0) or later. An unsigned build shows a security warning the first time: right-click the app and choose **Open**. |
| Linux | a `.deb`, `.rpm` or `.AppImage`, when the release has one | Not every release includes Linux packages; if not, [build from source](https://github.com/ezypezy22/qsoxchange#development). The `.deb` and `.rpm` pull in Hamlib. Needs WebKitGTK 4.1. The app appears under the **Hamradio** menu where there is one, otherwise under Internet. |

### Radio and rotator control on macOS and Linux

QSOXchange uses Hamlib for radios and rotators on a serial or USB port.

- **macOS:** `brew install hamlib`
- **Linux:** the packages install it; otherwise `sudo apt install libhamlib-utils`. Your user needs to be in the `dialout` group
  to open serial ports (`sudo usermod -aG dialout $USER`, then log out and in).

FLRig, TCI and FlexRadio don't need Hamlib. See [Radio control](Radio-Control).

## Updates

QSOXchange looks for a new version a few seconds after it starts. When there is one, an **Update** button appears in the title
bar: click it and QSOXchange downloads the update, installs it and restarts. **About** has **Check for updates**, and a switch to
stop it looking by itself. About also shows what's new in the update.

On Windows, from 26.12.36, an update or a newer installer installs over the old version and keeps your saved panel layout.

## Uninstalling

On Windows, the uninstaller closes QSOXchange (and any `rigctld` or `rotctld` it left running) first. Your settings are removed only
if you tick **Delete the application data**. Your databases and backups are never removed: they're in your Documents folder (see
[Your data and backups](Your-Data-and-Backups)).

## Moving from OpenVKCL

The first time QSOXchange runs, it copies OpenVKCL's settings, country file, MASTER.SCP, voice keyer recordings and custom contests
into its own settings folder. OpenVKCL's folder is left as it was, so you can keep using both.

OpenVKCL's logs (`.ovkcl`) aren't opened directly: use **Import log file…** in the log chooser (or double-click the file), and it's added to your
database as a new log. The original file isn't changed. See [Getting started](Getting-Started).
