# Lantern Vale — a tiny open-world game in one HTML file

A zero-dependency, offline-playable open-world game built for the make.fun
"Make the best open world game" bounty. Everything — world generation,
rendering, quest logic — lives in a single `game/index.html` (no build step,
no assets, no network).

## Play

Open `game/index.html` in any browser. That's it.

- **WASD** — move
- **Shift** — run
- **E** — talk to NPCs / collect lanterns

**Quest:** Three lanterns have gone out in the vale. Explore the world,
find 3 lanterns, and bring them back to the Night Watchman.

## What's inside

- **Procedural open world** — seeded value-noise terrain, 240×240 tiles,
  5 biomes (water, sand, grass, forest, rock), ~900 trees, collision
  (water and rock block movement)
- **Day/night cycle** — lighting shifts through the day; your lantern glow
  matters at night
- **NPCs with dialogue** — Night Watchman, Fisherman, Woodcutter
- **Collect-and-deliver quest** — gather 3 lanterns, return to complete
- **Minimap + camera follow** — always know where you are in the vale

## Tech

Vanilla JavaScript + Canvas 2D. `main.ts` is the typed entry descriptor;
the shipped build is the single self-contained HTML file so it runs
anywhere, offline, forever.
