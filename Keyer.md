# Keyer

F1–F12 send messages, as in N1MM+: recorded voice on phone, typed Morse on CW. Set it up on the **Keyer** tab of **Settings…**,
with its **Voice** and **CW** parts; the window's **Save** keeps your changes, and **Cancel** drops them. Right-clicking an F-key
opens it. (Up to 26.12.29, **Keyer…** in the title bar. In 26.12.30 and 26.12.31 the tab had a **Save keyer** button of its own,
and the window's Save didn't keep keyer changes.)

## Run and Search & Pounce

There are two sets of twelve messages: **Run** (for calling CQ) and **S&P** (for answering others).

- **Run** (or **Alt+U**) switches to the Run set and sets your **run frequency** where the radio is now.
- Tune away from the run frequency and the keyer switches to **S&P**; tune back and it's Run again.
- **Alt+U** switches sets by hand. **Shift+F-key** plays the other set's key without switching.
- **F1** is CQ, and switches to Run (without moving the run frequency).

## CQ repeat

**Alt+R** turns CQ repeat on (or off): F1 (CQ) goes out again and again, with a pause between, until you type a call or press
**Esc**. **Ctrl+R** (⌘R) jumps to the pause box beside CQ repeat; it's also on the Keyer tab.

**Esc** stops any message at once and stops transmitting. What you typed stays (from 26.12.31): **Alt+W** or **Wipe** clears it.

**CW messages queue** (from 26.12.30), as in N1MM+: press F5 and then F2 straight away, and all of F5 goes out, then F2. Esc stops
the one going out and drops any waiting. Pressing any F-key but F1 ends CQ repeat: the CQ going out finishes, and your message
follows it. Messages sent one straight after another have a word space between them (from 26.12.31): F5 then F2 is `VK1ABC 5NN`,
not `VK1ABC5NN`.

## ESM, Enter sends messages

*New in 26.12.31.* As in N1MM+, **Enter** can send the message the contact needs next, and log it at the end. **Ctrl+M**, or **ESM**
on the keyer bar, turns it on or off for the mode you're in: CW and phone each have their own, and it starts off. It works in contest
logs; in a general log Enter just logs.

| You're in | On the entry line | Enter sends |
| --- | --- | --- |
| Run | no call | F1 (CQ) |
| Run | a call | F5 + F2 (his call and the exchange), and goes to the exchange box |
| Run | the exchange sent, what came back missing | F8 (AGN?) |
| Run | what came back all there | F3 (TU), and logs |
| S&P | until the exchange is in | F4 (your call); the cursor stays on the call, Space moves on |
| S&P | the exchange all there | F2 (your exchange), and logs |

- The key Enter will send is **lit blue** on the bar, and the **Log** button glows when the next Enter logs.
- **A corrected call**: change the call after your exchange has gone, and the TU goes out with the new call first (CW).
- On **phone**, keys without a recording are passed over, for you to say; recorded ones play one after another.
- A dupe is worked like any other contact; the entry line still says DUPE.

With ESM on or off: **Insert** or **;** sends F5 + F2, **'** sends F3 and logs, and **Alt+Enter** logs without sending (with ESM) or
sends F3 and logs (without).

## Voice (phone)

Messages are `.wav` files played to the radio's sound input.

1. On the **Keyer** tab, under **Voice**, choose the **sound output** (to the radio) and **input** (your microphone).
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
| `{SEASON}` | the season's greeting (from 26.12.38): `MERRY XMAS` up to Boxing Day, then `HNY` to 6 January, and nothing the rest of the year, so `TU {SEASON}` can stay on F3 all year |

**▶ Send** tries a message, with `DX1CALL` and `009` filled in.

### Leading zeros and cut numbers

*New in 26.12.30.* As in N1MM+, the serial number (in `#` and in `{EXCH}`) can go out shorter:

- **Leading zeros**: sent as **T** (009 is `TT9`; the setting to start with), **O** (`OO9`), **0** (`009`), or **left out** (`9`).
- **Cut numbers** for its other digits: **none**, **0 and 9** (`T` and `N`), or **all** (1 `A`, 5 `E`, 7 `G`, 8 `D`, 9 `N`, 0 `T`).

Only the serial number is cut: a zone or anything else in the exchange goes as it is, and 599 is always `5NN`.

## Keys

| Key | Does |
| --- | --- |
| F1–F12 | Send that message (F1 is CQ) |
| Shift+F1–F12 | Send the other set's message |
| Ctrl+Shift+F1–F12 | Record a voice message |
| Alt+U | Switch Run / S&P |
| Alt+R | CQ repeat on / off |
| Ctrl+R (⌘R) | Go to the CQ repeat pause |
| Esc | Stop sending, and drop messages waiting |
| Ctrl+M | ESM on / off |
| Insert or ; | F5 + F2 |
| ' | F3 and log |
| = | The last message again |
| PgUp / PgDn | CW speed up / down |
