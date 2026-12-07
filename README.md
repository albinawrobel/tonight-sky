# Tonight's sky from Toronto

A single web page that shows what's up in the sky over Toronto right now.

**Live page:** https://albinawrobel.github.io/tonight-sky/

## What it does

- Shows the current date and time in Toronto (America/Toronto time zone).
- Lists the Moon and the planets (Mercury to Neptune) that are above the horizon,
  with their altitude, compass direction and brightness (magnitude).
- Lists the 20 brightest stars that are above the horizon, the same way.
- Says whether you can see each one: **Naked eye**, **Telescope only**, or **Too low**
  (under 10° above the horizon).
- Has a **City sky / Dark sky** toggle. City sky counts objects down to magnitude 4
  as visible, Dark sky down to magnitude 6.
- Updates itself every minute.

## How it works

- Plain HTML and JavaScript in one file, `index.html`, with no frameworks and no build step.
- Planet and Moon positions and brightness come from the
  [Astronomy Engine](https://github.com/cosinekitty/astronomy) library, loaded from a CDN
  and locked with a Subresource Integrity hash.
- Star positions are worked out by a hand-written function, `raDecToAltAz`, which
  converts right ascension and declination into altitude and azimuth.
  Open the browser console (F12) to see it checked against Astronomy Engine
  for all 20 stars. The differences are a few thousandths of a degree.

To run it locally, open `index.html` in a browser. It needs an internet connection
to load the library.

## Planned next

Four features, to be built in this order. Each stage is checked before the next
one starts, and everything stays in plain JavaScript in `index.html`.

1. **ISS live position.** A new "International Space Station" section below the
   stars. Every 10 seconds, fetch the ISS's position from the
   [Where the ISS at?](https://wheretheiss.at/) API
   (`https://api.wheretheiss.at/v1/satellites/25544`) and show its latitude,
   longitude, altitude (km), speed (km/h) and distance from Toronto (km).
   If the API fails or is slow, show a friendly message instead of breaking the page.

2. **ISS passes over Toronto.** Predict the ISS passes for the next 3 days using
   the [satellite.js](https://github.com/shashwatak/satellite-js) library and the
   latest ISS orbit data (TLE) from
   [CelesTrak](https://celestrak.org/NORAD/elements/gp.php?CATNR=25544&FORMAT=TLE).
   For each pass that gets higher than 10°, show the start time, highest altitude,
   and the directions it rises and sets. A pass is marked "Visible" only if the
   ISS is in sunlight while Toronto's sky is dark (Sun more than 6° below the horizon).
   If CelesTrak blocks requests from the browser (CORS), find a workaround.

3. **Sky map.** A round sky map above the tables, drawn on an HTML canvas.
   The centre is straight overhead (90°) and the edge is the horizon (0°), with
   N at the top, E on the left, S at the bottom and W on the right, like a star
   chart held above your head. The planets, Moon and bright stars are dots sized
   by brightness, with name labels. Stars use `raDecToAltAz`. Redraws every minute.

4. **Should I go outside?** A banner at the top with Toronto's hourly cloud cover
   for the next 6 hours from the free [Open-Meteo](https://open-meteo.com/) API
   (no key needed), and a verdict: "Clear, go look", "Partly cloudy" or
   "Cloudy, stay in". If a visible ISS pass is coming tonight, the verdict
   mentions it. If the weather API fails, the rest of the page keeps working.

No made-up test data goes into the final file.

### Other ideas

- Remember the City sky / Dark sky choice after a page reload (`localStorage`).
- Add atmospheric refraction to `raDecToAltAz`, so stars near the horizon sit at
  the right height.
- Correct the star positions for precession, so they match today's sky instead of
  the year 2000 (about 0.3° difference).
