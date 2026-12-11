# Antenna

> **New in 26.12.24.** If you don't see **Antenna…** (under **Settings ▾**, or in 26.12.24 on the title bar), update QSOXchange. It hasn't been tried
> on many controllers yet: if something looks wrong, say so on the [issues page](https://github.com/ezypezy22/qsoxchange/issues).

**Settings ▾ › Antenna…** in the title bar controls an **UltraBeam** antenna through its **RCU-06** controller. In a narrow window, Settings is
under **More ▾**.

## Connecting

1. Plug the RCU-06's USB port into the computer.
2. Open **Antenna…**, choose **UltraBeam (RCU-06) on a USB port**, and pick its **Port** (**Refresh** looks again; **Other…** lets
   you type one, such as `COM5` or `/dev/cu.usbserial-1410`).
3. Click **Connect**. The window stays open and shows the antenna once it answers.

QSOXchange connects again by itself when it starts, and every few seconds if the controller is unplugged or switched off.

## What the window shows and does

- **Where it's tuned**: the frequency and band, or *retracted*; **Moving** with a bar while the elements move; or that the
  controller is switched off or in one of its own setup screens.
- **Normal**, **180°**, **Both ways**: which way the antenna beams, without turning the rotator. The one it's in is lit.
- **Tune to the radio**: sends the radio's frequency to the antenna now.
- **Retract elements**: pulls the elements in, as before a storm or lowering the antenna. Click it twice (it asks *Sure?*).
  Tuning to a frequency brings them out again.
- The controller's firmware and the range it tunes.

## Following the radio

With **Follow the radio's frequency** ticked, the antenna retunes by itself when the radio has stayed on a frequency for a moment
(1.5 seconds) and is further than **Retune after** (25 kHz to start with) from where the antenna is tuned. That keeps the motors
still while you tune across a band. It works with any radio QSOXchange controls (see [Radio control](Radio-Control)): Hamlib,
rigctld, FLRig, FlexRadio and TCI, including the ones the RCU-06 can't follow on its own.

- **Only one should drive it**: if the RCU-06 also follows the radio over its own CAT lead, turn one of the two off.
- **Not while transmitting**: QSOXchange doesn't know when you're on the air, so it could retune while you are. Pause a moment on a
  new frequency before you transmit, or leave following off and use **Tune to the radio**.
- A frequency outside what the antenna tunes is left alone.
