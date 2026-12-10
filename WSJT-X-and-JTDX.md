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

## The WSJT-X light

Beside the clock in the title bar:

- **green**: data coming in;
- **grey**: waiting;
- **red**: a problem.

Click it for the WSJT-X settings, which say what's happening ("Receiving data successfully").
