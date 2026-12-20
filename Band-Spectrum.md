# Band spectrum

A picture of the band you're on, built from DX cluster spots: where the stations are, which ones you need, and how long
each has been there. It's in the **Advanced** view, above the entry line, in general and contest logs (contest logs from 26.12.30).

**It isn't your radio's panadapter.** The trace and waterfall are drawn from cluster spots, not from received signal: a peak means
someone spotted a station there in the last 30 minutes, not that you can hear it. The noise between the peaks is for the look only.

## Reading it

From top to bottom:

- **The band plan bar.** The band's CW, data and phone segments. Click one to zoom into it; click the highlighted one again (it
  reads *whole band ⤢*) to see all of the band.
- **The trace.** Each spotted call makes a peak at its frequency, labelled with its call. Click a label or its dot to tune the radio
  there and fill the call in; right-click for more (look the station up, work it, post it in the chat, or, from 26.12.39, chase the call or its country). If there are too many to label, some show
  only as dots: hover them, or zoom in.
- **The waterfall** (the bars under the trace). See below.
- **The scale**, in kHz, with a summary on the right: how many spots are in view, how many you need, and how wide the view is
  when zoomed.

When the radio is connected, a red line marks its frequency.

### Colours

From 26.12.37 each spot is judged as the [DX cluster](DX-Cluster-and-Spots#what-each-spot-is-worth) judges it, and coloured by
its best reason to work it. A needed spot's label carries the same tag as the cluster's.

| What you see                                   | Means                                                                  |
| ---------------------------------------------- | ---------------------------------------------------------------------- |
| The app's colour, a beam and halo, **CHASE**   | On your **chase list**                                                 |
| Orange, a beam and halo, **ATNO**              | A **new country**: not in your log at all                              |
| Yellow, a beam and halo, the band or mode      | **New on this band** (`17m`) or **on this mode** (`CW`)                |
| A dashed label                                 | Worth a look, not new: an award's new unit, or a confirmation to get   |
| The trace colour, a shorter peak               | Already worked on this band                                            |
| A ring round the dot, and *DXP*                | A DXpedition                                                           |
| A ripple spreading from a dot                  | A spot that has just come in                                           |

Point at a spot for every reason to work it and the beam heading, as in the DX cluster. Needed labels are placed first, so when
the band is crowded it's worked stations that lose their labels.

The call on the entry line is highlighted, and **✕ clear** under the scale takes it back off the entry line, as Esc does.

### In a contest log

> **New in 26.12.37.**

In a contest log the spectrum works as N1MM+'s band map does: each spot is judged by the contest's own rules, the same way the
entry line checks a call.

| What you see                                   | Means                                                                  |
| ---------------------------------------------- | ---------------------------------------------------------------------- |
| Orange, a beam and halo, **MULT**              | A **new multiplier**                                                   |
| The trace colour                               | A contact that counts, but no new multiplier                           |
| Greyed and struck through                      | A **dupe** (worked already on this band), or a contact that doesn't count in this contest |

Point at a spot for its multiplier and points ("New multiplier: JA2 · 3 points", or "Dupe: worked already on 20m"). The summary
under the scale reads *N spots · M new mults · D dupes*. The spots are judged again when the band's spots change and when you
log a contact, so a station you've just worked turns grey.

### Who's on the air now

> **New in 26.12.37.**

With the [Reverse Beacon Network](DX-Cluster-and-Spots) on (Settings › DX cluster), CW and RTTY spots show what the skimmers hear:

- **A small number after the call** is how many skimmers have heard the station in the last 10 minutes. It's green, with a green
  ring round the dot, when one of them is on your continent.
- **A faded label and dot** is a CW or RTTY spot no skimmer has heard in 10 minutes: the station has probably gone.

Point at a spot for the best signal, the skimmer that heard it and the speed. Phone and data spots aren't marked: skimmers can't
hear them. This is the same as the counts in the [DX cluster](DX-Cluster-and-Spots) list, asked again every 30 seconds.

## The waterfall

Each bar under the trace is one station, at the frequency it was last spotted on.

- **Time runs downwards.** The top edge is now and the bottom is 30 minutes ago; the dashed lines mark 10 and 20 minutes.
- **A bar's length is how long the station has been spotted.** It reaches down to its *first* spot in the last half hour. A long
  bar is a station that has been on that frequency a while (running, likely to still be there); a short one has just
  turned up.
- **Its width is the usual width of that kind of signal**, not a measurement: about 0.4 kHz in the CW segment, 0.6 kHz in the
  data segment and 2.4 kHz in the phone segment.
- **Its colour is the station's need**, as in the table above: orange and yellow for needed stations, the trace colour for
  worked ones.

So, at a glance: bright and long is a needed station that has been sitting there; bright and short is one that just appeared,
and worth a look before the pile-up starts.

A station drops off the spectrum and the waterfall 30 minutes after its latest spot.

## The next needed station

> **New in 26.12.37.**

In a contest log the buttons read **◀ Next** and **Next ▶**, and they (and the keys) go to the next station that isn't a dupe.

**Ctrl+↑** and **Ctrl+↓** (⌘ on a Mac), or **◀ Needed** and **Needed ▶** under the spectrum, go to the next needed station up or
down the band (on your chase list, a new country, or new on the band or mode). The radio tunes there and the call is filled in, as
a click does. It starts from the call on the entry line, or else the radio's frequency, so pressing again walks along the band.
Zoomed in, the spectrum moves to show it. When there's none further, it says so under the spectrum.

The keys work wherever you're typing, while the spectrum is on show (the Advanced view).

## Moving around

| To                                  | Do                                                               |
| ----------------------------------- | ---------------------------------------------------------------- |
| Zoom into a stretch                 | Drag across it, or click a segment on the band plan bar          |
| Zoom in or out                      | Scroll the wheel (it zooms round the pointer), pinch, or **+** / **−** |
| Move along the band, zoomed in      | Drag, scroll sideways, or Shift + scroll                         |
| See the whole band again            | Double-click, or the **0** key                                   |

The keys work when the spectrum has the focus: click on it first. Changing band shows the whole of the new band.

## The toolbar

Below the scale, on the right:

- **◀ Needed / Needed ▶** (**◀ Next / Next ▶** in a contest log): the next needed station down or up the band (see above).
- **− / +**: zoom out and in.
- **Waterfall**: show or hide the waterfall.
- **Sweep**: a band of light that crosses the spectrum every seven seconds, like a radar. It's for the look only and shows
  nothing more. It's off while the computer is set to reduce animations.
- **❄** (1 December to 6 January, from 26.12.38): the festive touches: snow falling down the waterfall, fairy lights along the
  top, and fireworks on the waterfall for a minute after 0000Z and after your local midnight on New Year's Day. On unless turned
  off; the snow and fireworks don't show when the computer is set to reduce animations.
- **↻**: ask the cluster for its recent spots again (`sh/dx`), if the spectrum looks stale.
- **Reset**: back to how it came: the app's colour, the usual height, the whole band, waterfall on, no sweep.
- **The colour dots**: the trace colour. The first one follows the colour bar at the top of the window; the others are amber,
  green, cyan, blue and white (ink in the light theme).

Drag the spectrum's bottom edge to make it taller or shorter (or focus it and use the arrow keys, Shift for bigger steps);
double-click the edge for the usual height. The spectrum remembers its colour, height, waterfall and sweep settings.

## See also

- [DX cluster and spots](DX-Cluster-and-Spots): the spots it draws, and the filters that hide some.
- [The screen](The-Screen): the views (the spectrum is in Advanced).
