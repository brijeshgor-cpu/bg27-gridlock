# BG27 GridLock

A minimalist tower defence game. Defend the energy core across 20 waves by placing geometric towers on a grid. Every tower you place changes the route enemies take, so the strategy is to build a maze that makes them walk further through your fire.

**Play it:** https://brijeshgor-cpu.github.io/bg27-gridlock/

The whole game is one file, `index.html` (plain HTML, CSS and JavaScript, no build step). Open it in a browser to play.

## How to play

- Pick a tower from the bottom bar (or press 1–6), then click an empty tile. On a touchscreen, the first tap shows a preview (the tower's range and the new route) and a second tap on the same tile builds it.
- The dashed line is the enemies' route. Before you build, the game shows how the route would change ("Route +3"). You can't seal the route completely.
- Kills earn energy. Tap a tower to upgrade it (up to level 3), move it, sell it or change its targeting. Anything built since the last wave refunds in full.
- Press **Launch wave** (or Space) to start. You can call the next wave early for bonus energy.
- From wave 8, Darts and Phantoms route around your strongest coverage; from wave 13, every unit does.
- Every fifth wave brings a boss: Bastion (shield), Disruptor (switches towers off), Hive (releases Swarm units) and Core Breaker (all of these).

On iPhone or iPad, open the link in Safari and choose Share → Add to Home Screen to play it full screen like an app. It works in portrait and landscape; if you rotate mid-game, the board turns to fit.

Keys: 1–6 towers, Space launch, U upgrade, M move, Del sell, Esc cancel, P pause, F speed.

## Towers

| Tower | Cost | Role |
|---|---|---|
| Pulse | 50 | Rapid single-target bolts |
| Arc | 90 | Lightning that chains between targets |
| Beam | 120 | Continuous beam that ramps to 3× damage, ignores armour |
| Nova | 140 | Splash shells for groups |
| Stasis | 80 | Slows units and reveals phased Phantoms |
| Barrier | 12 | Blocks a tile to lengthen the route |

## Score

| Part | Points |
|---|---|
| Waves held | Wave *n* is worth 100 × *n* (21,000 for all 20) |
| Enemies | 2 × the energy each kill paid |
| Core left | 250 per point of core health |
| Early calls | 150 per wave called early |
| Victory | 5,000 |
| Difficulty | × 0.75 Calm, × 1 Standard, × 1.5 Hard |

Progress saves at the start of each wave, and best scores are kept per difficulty, in the browser's local storage.

## Hosting

Served by GitHub Pages from `main`, root folder. A push to `main` updates the live game within a minute or two.
