# Tonight's sky from Toronto

A single web page that shows what's up in the sky over Toronto right now,
and whether it's worth going outside to look.

**Live page:** https://albinawrobel.github.io/tonight-sky/

## What it does

- **Should I go outside?** A banner at the top with Toronto's hourly cloud cover
  for the next 6 hours of darkness and a verdict: "Clear, go look",
  "Partly cloudy" or "Cloudy, stay in". During the day it looks ahead to when
  the sky gets dark. If the ISS makes a visible pass tonight, the banner says when,
  and what the cloud forecast is for that hour.
- **Sky map.** A round map of the sky: the centre is straight overhead and the
  edge is the horizon, with N at the top and E on the left, like a star chart
  held above your head. The Moon, planets and bright stars are dots sized by
  brightness, with name labels placed so they don't overlap.
- **Moon and planets.** The Moon and the planets (Mercury to Neptune) that are
  above the horizon, with their altitude, compass direction and brightness (magnitude).
- **Bright stars.** The 20 brightest stars that are above the horizon, the same way,
  plus Polaris, the North Star, which always sits due north and marks the way.
- **Can I see it?** Each object is marked **Naked eye**, **Telescope only**, or
  **Too low** (under 10° above the horizon). A **City sky / Dark sky** toggle sets
  the faintest magnitude that counts as visible: 4 in the city, 6 in the countryside.
- **International Space Station.** The ISS's live latitude, longitude, altitude,
  speed and distance from Toronto, updated every 10 seconds.
- **ISS passes over Toronto.** Every ISS pass in the next 3 days that climbs higher
  than 10°, with its start time, highest altitude, and the directions it rises and
  sets. A pass is "Visible" when the ISS is in sunlight while Toronto's sky is dark
  (the Sun more than 6° below the horizon).
- Shows the current time in Toronto and updates itself every minute.
- If any online service is down or slow, that section shows a short message and
  the rest of the page keeps working.

## How it works

Plain HTML and JavaScript in one file, `index.html`, with no frameworks and no
build step. The code is commented step by step.

| Part | Where the data comes from |
|---|---|
| Moon and planets | Calculated with [Astronomy Engine](https://github.com/cosinekitty/astronomy) |
| Bright stars | Calculated by a hand-written function, `raDecToAltAz` |
| ISS live position | [Where the ISS at?](https://wheretheiss.at/) API |
| ISS passes | [satellite.js](https://github.com/shashwatak/satellite-js) with the latest ISS orbit data (TLE) from [CelesTrak](https://celestrak.org/), or from Where the ISS at? as a backup |
| Daylight and Earth's shadow | Sun position from Astronomy Engine |
| Cloud cover | [Open-Meteo](https://open-meteo.com/) forecast API (free, no key needed) |

- Both libraries are loaded from the jsDelivr CDN and locked with Subresource
  Integrity hashes, so the browser refuses to run them if the files ever change.
- `raDecToAltAz` converts right ascension and declination into altitude and
  azimuth. Open the browser console (F12) to see it checked against
  Astronomy Engine for all 21 stars: the differences are a few thousandths of a degree.
- ISS passes are found by checking the ISS's position every 10 seconds for 3 days,
  which takes a fraction of a second.

To run it locally, open `index.html` in a browser. It needs an internet connection
to load the libraries and the live data.

Weather data by [Open-Meteo.com](https://open-meteo.com/).

## Ideas for later

- Remember the City sky / Dark sky choice after a page reload (`localStorage`).
- Add atmospheric refraction to `raDecToAltAz`, so stars near the horizon sit at
  the right height.
- Correct the star positions for precession, so they match today's sky instead of
  the year 2000 (about 0.3° difference).
