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
  there and fill the call in; right-click for more (look the station up, work it, or post it in the chat). If there are too many to label, some show
  only as dots: hover them, or zoom in.
- **The waterfall** (the bars under the trace). See below.
- **The scale**, in kHz, with a summary on the right: how many spots are in view, how many you need, and how wide the view is
  when zoomed.

When the radio is connected, a red line marks its frequency.

### Colours

| What you see                       | Means                                                  |
| ---------------------------------- | ------------------------------------------------------ |
| Orange, with a beam and halo       | A **new country**: not in your log at all              |
| Yellow, with a beam and halo       | **New on this band**: worked, but not on this band     |
| The trace colour, a shorter peak   | Already worked on this band                            |
| A ring round the dot, and *DXP*    | A DXpedition                                           |
| A ripple spreading from a dot      | A spot that has just come in                           |

The call on the entry line is highlighted, and **✕ clear** under the scale takes it back off the entry line, as Esc does.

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

- **− / +**: zoom out and in.
- **Waterfall**: show or hide the waterfall.
- **Sweep**: a band of light that crosses the spectrum every seven seconds, like a radar. It's for the look only and shows
  nothing more. It's off while the computer is set to reduce animations.
- **↻**: ask the cluster for its recent spots again (`sh/dx`), if the spectrum looks stale.
- **Reset**: back to how it came: the app's colour, the usual height, the whole band, waterfall on, no sweep.
- **The colour dots**: the trace colour. The first one follows the colour bar at the top of the window; the others are amber,
  green, cyan, blue and white (ink in the light theme).

Drag the spectrum's bottom edge to make it taller or shorter (or focus it and use the arrow keys, Shift for bigger steps);
double-click the edge for the usual height. The spectrum remembers its colour, height, waterfall and sweep settings.

## See also

- [DX cluster and spots](DX-Cluster-and-Spots): the spots it draws, and the filters that hide some.
- [The screen](The-Screen): the views (the spectrum is in Advanced).
