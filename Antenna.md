# Antenna

> **UltraBeam is new in 26.12.24, SteppIR in 26.12.25.** If you don't see an **Antenna** tab in **Settings…** (or
> **Antenna…** under **Settings ▾** up to 26.12.26, on the title bar in 26.12.24), update QSOXchange. It hasn't been tried on many controllers yet: if something looks wrong, say so
> on the [issues page](https://github.com/ezypezy22/qsoxchange/issues).

The **Antenna** tab of **Settings…** in the title bar controls a motorised antenna through its controller:

- an **UltraBeam**, through its **RCU-06** controller;
- a **SteppIR**, through its **SDA 100** or **SDA 2000** controller.

In a narrow window, Settings is under **More ▾**.

## Connecting

### UltraBeam

1. Plug the RCU-06's USB port into the computer.
2. Open **Settings… › Antenna**, choose **UltraBeam (RCU-06) on a USB port**, and pick its **Port** (**Refresh** looks again; **Other…** lets
   you type one, such as `COM5` or `/dev/cu.usbserial-1410`).
3. Click **Connect**. The window stays open and shows the antenna once it answers.

### SteppIR

1. Connect the computer to the controller:
   - **SDA 100**: its **Data Out** port, with a null-modem serial lead (or a USB serial lead) that has **only three wires**: TX, RX
     and ground. The other pins carry 5 volts, so don't use a fully wired lead.
   - **SDA 2000**: its USB port.
2. In the controller's own setup, note its **baud rate**, and put it in **AutoTrack** (General Frequency) mode.
3. Open **Settings… › Antenna**, choose **SteppIR (SDA 100 or SDA 2000) on a serial or USB port**, pick the **Port** and the same **Baud
   rate** as the controller, and click **Connect**.

QSOXchange connects again by itself when it starts, and every few seconds if the controller is unplugged or switched off.

## What the window shows and does

- **Where it's tuned**: the frequency and band, or *retracted*; **Moving** while the elements move (with a bar on an UltraBeam);
  or that the controller is switched off, in one of its own setup screens, or homing its elements.
- **Normal**, **180°**, **Both ways**: which way the antenna beams, without turning the rotator. The one it's in is lit. A SteppIR
  also has **¾ wave**, for its verticals.
- **Tune to the radio**: sends the radio's frequency to the antenna now.
- **Retract elements**: pulls the elements in, as before a storm or lowering the antenna. Click it twice (it asks *Sure?*).
  **Tune to the radio** brings them out again.
- **Calibrate** (SteppIR): homes the elements and sends them back out, to put the controller back in step with them, as after the
  power went off while they were out or moving. Click it twice.
- The controller's firmware (UltraBeam) or interface version (SteppIR), and the range it tunes (UltraBeam).

### SteppIR: "Not taking frequency changes"

After its elements are retracted, a SteppIR takes no frequency changes (AutoTrack is off) until it's tuned again. The window says
**Not taking frequency changes**, and following the radio pauses, so a retracted antenna stays in. **Tune to the radio** turns
AutoTrack back on and tunes it in one go.

## Following the radio

With **Follow the radio's frequency** ticked, the antenna retunes by itself when the radio has stayed on a frequency for a moment
(1.5 seconds) and is further than **Retune after** (25 kHz to start with) from where the antenna is tuned. That keeps the motors
still while you tune across a band. It works with any radio QSOXchange controls (see [Radio control](Radio-Control)): Hamlib,
rigctld, FLRig, FlexRadio and TCI, including ones the controller can't follow on its own.

- **Only one should drive it**: if the controller also follows the radio over its own radio lead, turn one of the two off.
- **Not while transmitting**: it waits while QSOXchange's keyer sends, and (from 26.12.33) while the radio says it's transmitting,
  whatever keyed it: the microphone, a footswitch, WSJT-X. Most radios say so (**TX** shows in the title bar); with one that can't,
  pause a moment on a new frequency before you transmit.
- **Only within its range**: **Only from … to … MHz** (from 26.12.33) keeps following inside the range the antenna covers, and
  Tune refuses outside it. A SteppIR doesn't say what it covers, so set it (13.8 to 54 for a 20 to 6 m yagi); an UltraBeam does.
- **Retracted stays in**: after **Retract elements**, following pauses until you tune the antenna, turn it or calibrate (from
  26.12.30; before, an UltraBeam went straight back out).
- **A tune the controller doesn't take** is tried again, up to three times, then left until the radio moves.
- A frequency outside what the antenna tunes is left alone.

## Helping test a SteppIR

SteppIR control is new and hasn't been tried on many controllers. If you have one, these checks help most. Untick **Follow the
radio's frequency** to start with, and don't transmit while the elements move.

- [ ] The frequency, band and direction in the window match the controller's display.
- [ ] Clicking **180°**, **Normal** and **Both ways** (and **¾ wave** on a vertical) moves the elements, and the lit button changes.
- [ ] **Moving** shows while the elements move, and **Ready** once they stop (not *Moving* all the time, or never).
- [ ] **Tune to the radio** retunes the antenna to the radio.
- [ ] **Retract elements** homes them and shows *Not taking frequency changes*; **Tune to the radio** brings them out again.
- [ ] **Calibrate** homes the elements and sends them back to the frequency.
- [ ] Pulling the lead shows an error, and it reconnects when it's plugged back in.
- [ ] With **Follow the radio's frequency** ticked, the antenna retunes after the radio settles more than 25 kHz away, and a
  retracted antenna stays in until **Tune to the radio**.

Please report what you find on the [issues page](https://github.com/ezypezy22/qsoxchange/issues), with the controller (SDA 100 or
SDA 2000) and its firmware, your antenna model, the interface version the window shows, and the diagnostics report (**About › Copy
diagnostics report**).
