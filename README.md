# Lost Rover

A pixel-art deduction game set on the real Moon. A rover has gone silent. You fly an orbiter, choose which instrument to use at each stop, plan your orbit around a limited fuel supply, and finally pick the rover out of boulders, craters and old landers in a close-up image before its battery runs out.

## Play

Open `index.html` in a browser. Everything is in that one file; it only loads two Google Fonts.

## How it works

- **Last packet:** the rover's final message tells you its terrain (mare or highlands) and how high Earth stood in its sky, which narrows it to a band on the near side or puts it on the far side.
- **Sunlight:** the day/night line is fixed for each mission. Radio only hears a rover that is in sunlight, so silence can mean "far away" or "in the dark".
- **Instruments:**
  - **Radio** (4 min): distance bands, plus a bearing when the signal is strong.
  - **Thermal** (8 min): is the rover within 500 km, and is it in sunlight or shadow?
  - **Radar** (12 min): distance to ±40 km, day or night, up to 700 km away.
  - **Hi-res camera** (6 min): a close-up of the 90 km circle. Click the rover to win; a wrong pick costs 8 minutes. Look for twin wheel tracks, a mast and a dark panel. Low sun gives long shadows, high sun flattens everything, and at night only a blinking heater light gives it away.
- **Orbit and fuel:** the orbiter only moves forward along its orbit. Targets within 240 km of the ground track cost only time. Anything else needs a plane change that burns fuel: **Fuel-saver** waits for the cheapest burn point, **Fast** burns immediately.
- Nothing is shaded for you: the rings are the clues, and working out where they overlap is the puzzle.
- The rover's battery lasts 8 hours of mission time.

## Modes

- **Daily**: the same rover for everyone each day, with a shareable result.
- **Practice**: a new rover every game.
- **Hard**: the rover keeps driving while you search, so older clues go stale.

The Moon map is generated from real maria, craters and landing sites, using their approximate coordinates and sizes.
