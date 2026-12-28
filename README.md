# Hammer & House — 4 Ends, 32 Stones, 12 Feats

![make.fun](https://img.shields.io/badge/make.fun-Best%20Curling%20Game-e33b4e)
![ends](https://img.shields.io/badge/ends-4-2f7fe0)
![stones](https://img.shields.io/badge/stones-32-f2b33d)
![feats](https://img.shields.io/badge/feats-12-57d977)
![offline](https://img.shields.io/badge/plays-offline-123c5c)

A complete curling match against Skip Ada, who talks back: **4 ends, 8 stones
an end, hammer advantage, guards, draws, take-outs, freezes, steals and
12 feats** to chase. Top-down pebbled sheet, glossy handled stones for both
teams, brush-trail sweeping, and the end, hammer and score always on screen.

**Bounty:** https://make.fun/competitions/best-curling-game-20261228-2125

## Play

Open `game/index.html` in desktop Chrome (no network, no build step), or:

```sh
node serve.ts   # then open http://localhost:8080
```

- **Mouse** — aim the dotted curl path
- **Hold mouse / SPACE** — charge power (green zone = your shot call), release to throw
- **Hold while sliding** — SWEEP: straighter and farther, brush trail flying
- **A / D** — spin left / right (S = straight) · **1/2/3** — Draw · Guard · Take-out
- **← →** fine aim · **M** mute · **R** restart

Closest stone scores; every stone of yours nearer than Ada's best adds a
point. Win an end and Ada takes the hammer; blank it and the hammer swaps.
Three difficulties (Club / Pro / Olympian) change how straight Ada throws.

## What's inside

- Real curl physics: friction, late curl as the stone slows, elastic
  collisions, take-outs, hog-line rule, out-of-bounds removal
- An AI skip who draws, guards her counting stone, and blasts yours out
- Scoreboard by end, hammer indicator, stones-remaining pips, live
  "counting" readout, shot-call power zones, feat checklist, next target
- Synthesised sound (release, stone clack, sweeping, cheers) — no assets
- `main.ts` hands the game in: copies `game/` + `screenshots/` to `/output`
  and writes `dossier.json` with the vendored make.fun library

MIT licensed. Original art, names and code.
