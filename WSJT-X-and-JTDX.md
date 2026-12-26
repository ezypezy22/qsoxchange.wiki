# WSJT-X and JTDX

A contact logged in WSJT-X (or JTDX) is logged in the open QSOXchange log too, with its time, band, mode, reports, grid square and any
contest exchange.

- One already in the log (same station, band and mode within two minutes) is skipped.
- One the log won't take (a contest log on another band, say) is reported rather than logged.

## Setting it up

In QSOXchange, **Settings › WSJT-X**: turn it on. QSOXchange can listen in either or both of two ways.

### The UDP Server

In WSJT-X, **File › Settings › Reporting › UDP Server**:

- address `127.0.0.1`, port `2237` (the usual); or
- a **multicast** address such as `224.0.0.1`, to share WSJT-X with JTAlert or GridTracker at the same time.

Tick the boxes to accept UDP requests.

### The ADIF broadcast

WSJT-X's **Secondary UDP Server** (the one N1MM+ and Log4OM use) sends each logged contact as ADIF. In **File › Settings ›
Reporting**, tick **Enable logged contact ADIF broadcast**, set its port to the same as QSOXchange's (2333 is usual), and tick **Use
TCP/IP** if you want TCP. In QSOXchange, tick **Also hear its logged-contact ADIF broadcast**.

A contact that arrives both ways at once is logged once.

## Sharing the radio (no OmniRig)

Only one program can open the radio's port. With the radio connected to QSOXchange through **Hamlib**, QSOXchange can share it,
so WSJT-X or JTDX tune and key the radio through QSOXchange: no OmniRig, and QSOXchange keeps following the radio, tuning it from
spots and bands. *New in 26.12.24.*

1. Close OmniRig and anything else using the radio's port.
2. In QSOXchange, **Settings… › Radio** (up to 26.12.26, **Settings ▾ › Radio…**): **Radio on a USB or serial port (Hamlib)**,
   your model, port and baud rate. Tick **Share the radio with WSJT-X / JTDX** (port **4532**, Hamlib's usual), and **Connect**.
3. In WSJT-X or JTDX, **Settings › Radio**: Rig **Hamlib NET rigctl**, Network Server `127.0.0.1:4532`, PTT Method **CAT**. **Test
   CAT** turns green, and **Test PTT** keys the radio.

Start QSOXchange and let it connect to the radio **before** WSJT-X or JTDX; started first, they report a rig error until it has.
Only programs on the same computer can connect. If another program already has the port, Radio… says so: close it, or choose
another port in both.

## A call clicked there goes in the Call box

From 26.12.41 (thanks to Chris, VK3IK), the station you click to work in WSJT-X or JTDX goes straight into QSOXchange's **Call**
box, with its grid square if it sent one. Its heading, the rotator's **Turn** and its details show at once. A different call you've
typed in the box yourself is left alone. It needs only the UDP Server above.

## Needed stations in the decodes

From 26.12.36, a station decoded in WSJT-X or JTDX that you need, or that's on your chase list, gets the same **NEEDED** alert as a
DX cluster spot. See [DX cluster and spots](DX-Cluster-and-Spots#needed-station-alerts).

## The WSJT-X light

Beside the clock in the title bar:

- **green**: data coming in;
- **grey**: waiting;
- **red**: a problem.

Click it for the WSJT-X settings, which say what's happening ("Receiving data successfully").
