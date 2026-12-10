# VK Shires and NZART contests

## WIA VK Shires

VK stations send RS(T) and their **shire code** (`59 BU4`); stations outside VK send RS(T) and their **CQ zone** (`59 32`). Shires
and zones count as multipliers on each band and mode, and a station can be worked again after four hours on the same band and mode.

### The shire list

Codes are checked against the WIA's own list, **Shire.db3** (the same file VKCL uses), which changes from time to time.
QSOXchange reads the WIA's file rather than keeping its own copy. It downloads the first time QSOXchange starts.

When the WIA publishes a new list, update it under **Settings › Code lists**:

- **Download latest** fetches it from the [WIA VK Shires page](https://www.wia.org.au/members/contests/wavks/);
- **Import file…** takes a copy you've been sent.

A file that isn't a shire list leaves the old one in place.

With the list in place, the Shire/Zone box shows the shire's name (or "CQ zone 32") as you type, and **warns about a code that isn't
on the list**: the WIA deducts points for those, and they don't count as multipliers. Type part of a code or a place name (`bu`,
`bunda`) for a list of matching shires: arrows choose, Enter, Space or Tab takes one. The setup checks your own shire the same way.
Without the file, any code is accepted and counted, and the entry line says the list is missing.

### Rovers

Choose **ROVER** as the station category. When you move, click **Moved…** next to Sent on the entry line and choose the new shire;
contacts from then on send it.

- Each shire you operate from counts its multipliers again.
- Stations can work you again once you're in a new shire, and a rover you work from a new shire isn't a dupe.
- A contact less than 5 minutes after the last one from a different shire is flagged, as the rules require that gap.
- The rules require at least two shires.

## NZART HF contests

**Jock White Memorial Field Day**, **Memorial Contest** and **Sangster Shield**: one-hour (or half-hour) periods, separate serial
numbers per band, and branch-number multipliers. The branch box fills in from your last contact with that station.

## NZART VHF-UHF-SHF-EHF contests

**DX Weekend**, **Low Band**, **Microwave** and **Field Day**: hourly periods, the Table 1 distance scores, points per km above 70 cm,
and the machine-mode, QRP and field-station multipliers. Microwave bands are labelled in GHz (`1.2G`, `2.3G`, …); Cabrillo uses the
usual band names. Distances are worked out as described in
[Radial distance scoring](https://github.com/ezypezy22/qsoxchange/blob/main/docs/radial-distance-scoring.md).

- **Locators**: QSOXchange uses Maidenhead locators only (NZART also accepts latitude and longitude). Use 8 characters above 2.4 GHz,
  where the rules ask for about 1 km precision.
- **Times**: the NZART contests assume the usual NZ daylight-saving dates. Periods start at 04:00 UTC on the Saturday (17:00 NZDT),
  and the Low Band contest's Sunday period is widened to cover the end of daylight saving overnight.
- **Claiming multipliers**: tick the bands you ran QRP on, and set *Station* to PORTABLE (field station), in the log setup.

### Sending your log

**Log ▾ › Score sheet** writes per-band sheets (CSV) with the period, points, running total and new multipliers for each contact,
and a band and mode summary. For the VHF contests, email it with your station details and signed declaration to
vhfcontest@nzart.org.nz within two weeks.
