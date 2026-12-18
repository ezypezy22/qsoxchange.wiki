# World map

The World map tile shows spots, your contacts and who hears you, live. Pop it out for a window of its own that it fills.

## What's drawn

- **Spots**: each cluster spot is an arc, from the DX station to you (or, with **Spotter**, from the spotter's country to the DX),
  coloured by band. Stations spotted in the last half hour stay as dots. In a general log, countries you haven't worked are marked
  in gold.
- **QSOs**: each contact you log is a white arc from you to them, with the callsign.
- **The call you're typing**: a dashed path from your station, with its beam heading and distance, short and long path.
- **Heard**: a ring for each station that heard you in the last half hour, from the DX cluster's spots of you and (if turned on) the
  Reverse Beacon Network and PSK Reporter.
- **Log**: every contact in the log as a dot in its band's colour, at its grid square, or else the middle of its country.
- **Greyline**: the night side shaded, the greyline (dawn and dusk) as a band of its own, and a sun where it's overhead. (Called
  **Night** before 26.12.27.)
- **Aurora**: NOAA SWPC's live OVATION forecast, a green glow where the aurora can be seen. Polar paths through it flutter.
- **DXCC**: the land coloured by DXCC entity: confirmed, worked or not worked yet, with a count of each, and dots for entities too
  small to see. Pick a band under the map to see it for that band.
- **Grids** (from 26.12.36): the Maidenhead fields, then the squares and their names as you zoom in, and each square you've worked
  or confirmed (LoTW or card) filled in, with a count. Pick a band to see one band. In a general log it counts every log in your
  database; in a contest log, that log.
- **The beam**: with a rotator connected, where the antenna points.
- **Santa** (Christmas Eve, from 26.12.38): a sleigh following midnight westward round the world, from the date line at 1200Z on
  the 24th, with the time he has left. He shows in a replay of that time too.

Each layer can be switched on and off. The band key under the map lists the bands in use: click one to show only that band.

Places are the middle of each country from the country file (or the grid square, where known), so arcs end at the country, not
the station.

## Maps and looks

- **▦** cycles three maps: **World** (flat), **Beam** (centred on you, so a straight line is a beam heading, with rings at 5000,
  10000 and 15000 km) and **Globe** (drag to turn it).
- **◐** changes how the Earth looks: **Dots** (clearest under spots), **Satellite** (NASA's Blue Marble) or **City lights** (NASA's
  Black Marble), which work offline; or **Esri imagery** (satellite and aerial photos) or **Esri streets** (countries, roads and
  places), fetched from Esri, so they need the internet (*new in 26.12.27*). With Greyline on, Satellite shows
  city lights on the night side, and the others are shaded.
- **Ambient** flies recent spots again between new ones so the map keeps moving; **Replay** flies the last half hour.

## Moving around

- Drag to move. **+** and **−**, or Ctrl/⌘ and the wheel, zoom (the wheel alone in a popped-out map).
- **⌖** centres on your station; a double-click resets the view.
- Hover a dot for the call, country, frequency, band, beam heading and distance. Click a spot to tune to it.
- **Alt-click** turns the rotator there.

## Going back in time

The time slider under the map goes back up to six hours. Drag it, or press play to watch spots, reports, your contacts and the day
and night line go by at 30, 120 or 600 times real speed.

## Heard chart

**Heard chart** shows the stations hearing you (from RBN and PSK Reporter) by beam heading and distance, shaded by signal strength,
with the busiest directions. Choose how far back (15 minutes to everything kept), the band and the source.

## Saving

**⤓** saves the map as a PNG, with a title, the time and the band key.
