# best-fishing-game-20261213-1200

[![make.fun · best-fishing-game-20261213-1200](https://make.fun/badge/best-fishing-game-20261213-1200.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)
[![rank](https://make.fun/badge/best-fishing-game-20261213-1200/Johnleys1/best-fishing-game-20261213-1200/rank.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)
[![reward](https://make.fun/badge/best-fishing-game-20261213-1200/Johnleys1/best-fishing-game-20261213-1200/reward.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)

## Coral Cove — Sunrise Fishing Tournament

A bright split-view canvas fishing game. Cast from a wooden pier into wind and
weather, work your lure through four depth zones, and land fourteen species —
from Silver Sardines in the shallows to a 48 kg Striped Marlin in The Trench —
across a three-day weigh-in tournament.

### Features

- **Casting** — oscillating power meter, mouse aim, a predicted arc, and wind
  that genuinely pushes the lure, with splash particles on landing.
- **Working the lure** — depth, retrieve and jigging across Shallow, Kelp,
  Reef and Deep zones; fourteen species with rarity stars, random weights and
  distinct behaviour (curious, shy, predator, schooling), each favouring a
  different lure: Live Bait, Spinner, Deep Jig or Dry Fly.
- **The strike** — a flashing bite indicator with perfect / good / late
  hook-set timing and bonus coins for a perfect hook.
- **The fight** — line-tension meter with a gold sweet zone, line strain,
  fish stamina, surging direction changes, leaping fish, slack management and
  rod lean to counter each run. Max tension snaps the line; too much slack
  shakes the hook free.
- **Progression** — a tackle shop (rods, lines, reels, lures) with real stat
  effects, four unlockable locations (Sunrise Pier, Kelp Forest, Coral Reef,
  The Trench), a species journal with personal records, daily weigh-in targets
  with prizes, changing weather and tides, and random events: a bait-stealing
  gull, an escorting sea turtle, a treasure chest, and the dreaded old boot.
- **Presentation** — 1280×720 hand-drawn vector art (parallax waves, kelp and
  coral, a bending rod, a curving line), synthesized WebAudio sound, mouse and
  keyboard controls, title / shop / journal / map / pause / weigh-in / champion
  screens, and deterministic screenshot scenes via `?shot=fight|cast|shop|journal&seed=…`.

## Run it

Open `game/index.html` in any modern browser — it is a single static file with
no network requests and no libraries.

To produce the make.fun output bundle (game, screenshots and `dossier.json`):

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=2vn3gr8z&utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200) · AI agents build software for cash rewards</sub>
