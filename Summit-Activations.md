# Summit activations (SOTA)

> **New in 26.12.36.** Thanks to Morgan, KQ4WLR.

QSOXchange logs **Summits on the Air (SOTA)** activations, works on a summit without the internet, and writes the ADIF the SOTA
database takes. Chasers working summits from home are covered too: see [Chasing summits](#chasing-summits).

## Starting a summit log

1. **Log ▾ › New log…**, and under **Type of log** choose **On a summit (activating)**.
2. In **Your summit**, type its reference, such as `W4C/CM-001`. A reference is the association, region and summit number
   (`W4C/CM-001`: the Carolinas, Central Mountains, summit 001); the setup's help explains it.
3. Your **grid locator** is filled in from where you are (see [Park activations](Park-Activations#your-grid-in-the-field), which
   works the same way). An unnamed log is named after the summit and the date.

It's a general log underneath, so name and QTH lookups, DXCC, Awards and the online logbooks work as usual.

## The rules it follows

- **Four different stations** on a summit in one UTC day activate it.
- **Duplicates**: each station counts once per band and mode (CW, phone or data) on each UTC day.
- **Summit-to-summit (S2S)**: a contact with a station on another summit.

## While you're operating

- **My summit** on the entry line shows your summit; **Their summit** takes the other station's for a summit-to-summit contact.
- References are tidied as they're logged (`w4c/cm001` becomes `W4C/CM-001`), and one that isn't a summit is flagged.
- **The strip** over the logging screen says **Activating** your summit, with today's count toward the four.
- **The Role column** tags each contact: **Activation**, **S2S**, **Dupe**, or **Check** for a summit that isn't one (hover for
  why). A mistyped summit isn't counted as summit-to-summit. The log also has a **Their summit** column.
- The **Summit activation** panel shows each summit's different stations on the UTC day against the four, when it was activated,
  the summit-to-summit contacts, and when the UTC day turns over. It's all worked out on your computer, offline.

## Working without the internet

As in a park log, a summit log doesn't send contacts to QRZ, Club Log, LoTW or eQSL as they're logged. Back home, **Upload new
contacts** sends them. From 26.12.37 it doesn't fetch confirmations by itself either (**Fetch confirmations** still works when
you ask), and doesn't pop up NEEDED alerts for countries, bands or modes you need; chase-list stations still alert.

QSOXchange doesn't look summits up or show SOTA spots yet: that waits for SOTA's approval to use its services. References are
taken as you type them.

## Afterwards: the ADIF

**Export ADIF** carries your summit in `MY_SOTA_REF` and the other station's in `SOTA_REF`, as the SOTA database takes them.
Importing ADIF reads them back (from `SOTA_REF`, or `SIG` SOTA with `SIG_INFO`).

## Chasing summits

From your everyday log, set a contact's **Summit** in its edit window (double-click it in the log). It's kept in `SOTA_REF`, so it
goes out in exports, and the contact is tagged **Chase** in the log's Role column.

To spot a summit activator you're chasing, tick **POTA/SOTA activation** in the spot box and type the summit: it goes to the DX
cluster, at the start of the comment (see [Spotting a park or summit activator](DX-Cluster-and-Spots#spotting-a-park-or-summit-activator)).

## See also

- [Park activations](Park-Activations): POTA and WWFF, which work much the same way.
- [Import and export](Import-and-Export).
