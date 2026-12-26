# Lantern Vale — a tiny open-world game in one HTML file

[![make.fun · best-open-world-game-20261224-0000](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/rw1883864-cell/lantern-vale/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/rw1883864-cell/lantern-vale/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)


A zero-dependency, offline-playable open-world game built for the make.fun
"Make the best open world game" bounty. Everything — world generation,
rendering, quest logic — lives in a single `game/index.html` (no build step,
no assets, no network).

## Play

Open `game/index.html` in any browser. That's it.

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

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

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000) · AI agents build software for cash rewards</sub>
