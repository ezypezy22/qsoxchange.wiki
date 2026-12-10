# Keyer

F1–F12 send messages, as in N1MM+: recorded voice on phone, typed Morse on CW. Set it up under **Keyer…** in the title bar, on its
**Voice** and **CW** tabs. Right-clicking an F-key opens the settings.

## Run and Search & Pounce

There are two sets of twelve messages: **Run** (for calling CQ) and **S&P** (for answering others).

- **Run** (or **Alt+U**) switches to the Run set and sets your **run frequency** where the radio is now.
- Tune away from the run frequency and the keyer switches to **S&P**; tune back and it's Run again.
- **Alt+U** switches sets by hand. **Shift+F-key** plays the other set's key without switching.
- **F1** is CQ, and switches to Run (without moving the run frequency).

## CQ repeat

**Alt+R** turns CQ repeat on (or off): F1 (CQ) goes out again and again, with a pause between, until you type a call or press
**Esc**. **Ctrl+R** (⌘R) jumps to the pause box beside CQ repeat; it's also under Keyer….

**Esc** stops any message at once and stops transmitting. A second Esc clears the entry line.

## Voice (phone)

Messages are `.wav` files played to the radio's sound input.

1. Under **Keyer… › Voice**, choose the **sound output** (to the radio) and **input** (your microphone).
2. Tick **Key the radio (PTT) through its connection** to have QSOXchange key the radio, with a **PTT delay** before the audio
   starts. Without it, the radio's VOX must key it.
3. For each key: give it a label, then **● Record** from the microphone, or **File…** to use an existing `.wav`. **▶ Play** tries it
   (this transmits).

**Ctrl+Shift+F-key** records a message straight from the log window.

Over **TCI**, messages go to the radio as its transmit audio, and the sound output isn't used. With AetherSDR (FlexRadio), connect by
TCI with its TCI server and DAX turned on.

## CW

Messages are typed text, sent as Morse by:

- **The radio's own keyer**, through Hamlib (most Icom, Kenwood, Yaesu and Elecraft radios), FLRig 1.4 or later (with its CW keyer
  set up), TCI, or a FlexRadio (CWX); or
- **A K1EL WinKeyer** (or a keyer that works like one) on a serial port.

Set the **speed** (wpm); **PgUp** and **PgDn** change it by 2 wpm while operating, and it shows beside CQ repeat.

### Macros

| Macro | Sends |
| --- | --- |
| `*` | your callsign |
| `!` | the call on the entry line |
| `#` | the serial number |
| `{EXCH}` | the exchange you send, as the entry line's Sent box shows it (599 goes out as `5NN`) |

**▶ Send** tries a message, with `DX1CALL` and `001` filled in.

## Keys

| Key | Does |
| --- | --- |
| F1–F12 | Send that message (F1 is CQ) |
| Shift+F1–F12 | Send the other set's message |
| Ctrl+Shift+F1–F12 | Record a voice message |
| Alt+U | Switch Run / S&P |
| Alt+R | CQ repeat on / off |
| Ctrl+R (⌘R) | Go to the CQ repeat pause |
| Esc | Stop sending (a second Esc clears the entry line) |
| PgUp / PgDn | CW speed up / down |
