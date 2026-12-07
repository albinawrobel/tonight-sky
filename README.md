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

- Remember the City sky / Dark sky choice after a page reload (`localStorage`).
- Add atmospheric refraction to `raDecToAltAz`, so stars near the horizon sit at
  the right height.
- Correct the star positions for precession, so they match today's sky instead of
  the year 2000 (about 0.3° difference).
