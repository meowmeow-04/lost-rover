# Lost Rover

A pixel-art deduction game set on the real Moon. A rover has gone silent; you steer an orbiting satellite whose camera sees one 90 km circle at a time, time-warp around the Moon to each spot you pick, and use signal-strength rings and rover tracks to find it before its battery runs out.

## Play

Open `index.html` in a browser. Everything is in that one file; it only loads two Google Fonts.

## How it works

- Pick a target on the globe or the corner map, then press **Fly & scan**.
- Each scan reports how far the rover is: strong (90–250 km), moderate (250–600 km), weak (600–1,200 km), faint (1,200–2,400 km) or no signal.
- A strong signal also shows the rover's tracks and which way they lead.
- Flying costs battery. You have 5 hours of mission time.

## Modes

- **Daily**: the same rover for everyone each day.
- **Practice**: a new rover every game.
- **Hard**: the rover keeps driving while you search, so older clues go stale.

The Moon map is generated from real maria, craters and landing sites, using their approximate coordinates and sizes.
