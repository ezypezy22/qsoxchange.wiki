# Radio control

With a radio connected, the entry line's band, mode and frequency follow the radio, clicking a spot tunes it, and the keyer can key
it. Choose **Settings…** in the title bar, then the **Radio** tab, pick how to connect, and **Connect**. The connection is remembered and made again when
QSOXchange starts.

## Ways to connect

| Connect via | Use it for |
| --- | --- |
| **Radio on a USB or serial port (Hamlib)** | Any radio [Hamlib](https://hamlib.github.io) supports. Search for the model, pick the serial port and baud rate. QSOXchange runs Hamlib's `rigctld` for you and restarts it if the radio is switched off and on. |
| **Hamlib rigctld already running** | A `rigctld` you run yourself, perhaps on another computer (default port 4532), e.g. `rigctld -m 3073 -r /dev/ttyUSB0 -s 19200`. |
| **FLRig** | FLRig's XML-RPC (default port 12345). |
| **TCI** | SDR software with a TCI server: cudaSDR (port 50001), ExpertSDR (40001) or Thetis. Turn the TCI server on in the SDR program. |
| **FlexRadio** | 6000, 8000 and Aurora series, straight over the network (port 4992). No SmartSDR CAT or DAX needed, so it works on macOS and Linux too. **Find radios** fills in the address. |
| **No radio** | Choose the band and mode by hand. |

### Hamlib tips

- If the radio doesn't answer, set the **baud rate** to match the radio's CAT or CI-V USB setting.
- **Other…** in the port list takes a port name by hand (`/dev/ttyUSB0`, `COM3`).
- **Extra rigctld options** passes settings to Hamlib, e.g. `--set-conf=civaddr=0xA2` for an Icom on a non-default address.
- **Share the radio with WSJT-X / JTDX** lets them use the radio through QSOXchange: see
  [Sharing the radio](WSJT-X-and-JTDX#sharing-the-radio-no-omnirig).
- `rigctld` comes with the Windows installer. On macOS, `brew install hamlib`. On Linux the packages install it (or
  `sudo apt install libhamlib-utils`), and your user must be in the `dialout` group.

### TCI and FlexRadio

- The SDR pushes frequency and mode changes as they happen.
- **Mark logged contacts on the SDR's band display** puts each contact you log as a spot on the panadapter. Contacts logged while
  running (at your CQ frequency) aren't marked, as they'd only pile up on your own frequency.
- **FlexRadio**: QSOXchange follows the **transmit slice**, so SmartSDR (or another client) must have a slice open. With none open it
  stays connected and says so in the title bar. On a Mac, allow QSOXchange under **System Settings › Privacy & Security › Local
  Network** the first time.
- Clicking a spot over TCI also switches the radio to the spot's mode.

## What the radio does for you

- **Band, mode and frequency** on the entry line follow the radio. The band buttons choose the band, but the Mode list and the
  log-time clock aren't shown, as the radio gives the mode and the time is now.
- **Clicking a spot** (cluster, spectrum, map, DXpeditions) tunes the radio there.
- **PTT** for the voice keyer goes through the radio connection (or use the radio's VOX).
- **CW** can be sent by the radio's own keyer. See [Keyer](Keyer).
- **The frequency** shows in the title bar and as a line on the [band spectrum](Band-Spectrum).

## Problems

See [Troubleshooting](Troubleshooting#radio). **More ▾ › About QSOXchange › Copy diagnostics report** includes the radio connection's state.
