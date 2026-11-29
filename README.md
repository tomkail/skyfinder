# Skyfinder

Point the back of your phone at the sky to find the Sun, Moon, planets, spacecraft, bright stars, nebulae and galaxies.
Live at https://tomkail.github.io/skyfinder/

## Controls
- **Swipe ▲ ▼** – change group (Visible now, Planets, Man-made objects, Solar System, Nearest stars, Giant stars, Deep sky)
- **Swipe ◂ ▸** – step through the group's items, wrapping round. The first entry, **All**, hunts the whole group: every member is marked and the arrows lead to the nearest one you haven't logged. Swiping right from All starts with the item nearest where you're pointing
- **Drag up/down on the screen edges** – zoom (1×–40×)
- **Drag the bottom dial** – travel in time (tap the unit button to switch minutes/hours/days/months/years, NOW to return)
- **Tap a locked target** – close-up (Jupiter shows its four big moons in their real positions)
- **Two-finger drag sideways** – correct the compass so drawn objects line up with the camera view
- **◉** camera view · **♪** sound · **☰** logbook

On a computer: drag to look, ↑ ↓ groups, ← → items, scroll to zoom, shift+scroll or `[` `]` for time, space for close-up.

## Data
- Planets: JPL Keplerian elements (valid 1800–2050); Moon: low-precision lunar theory (~0.3°)
- ISS, Tiangong, Hubble: TLEs refreshed daily into `tle.txt` by a GitHub Action, propagated with [satellite.js](https://github.com/shashwatak/satellite-js) (MIT, `vendor/`)
- Voyager 1/2 and New Horizons: approximate straight-line model from 2025 positions; JWST: placed at Sun–Earth L2
- Stars and deep-sky objects: J2000 catalogue positions, distances and radial velocities
