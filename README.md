# BG27 GridLock

A minimalist tower defence game. Defend the energy core across 100 levels by placing geometric towers on a grid. Every tower you place changes the route enemies take, so the strategy is to build a maze that makes them walk further through your fire.

**Play it:** https://brijeshgor-cpu.github.io/bg27-gridlock/

The whole game is one file, `index.html` (plain HTML, CSS and JavaScript, no build step). Open it in a browser to play.

## Help and guide

**Help and guide** on the main menu (and **Help** in the pause menu) opens an in-game guide with four tabs:

- **Basics:** how to build, stretch the route, upgrade and hold waves, with screenshots, plus the game modes and a glossary.
- **Towers:** every tower drawn as in the game, with cost, unlock level, range, damage, whether it hits flyers and what it's best for.
- **Enemies:** every enemy and boss, with health, speed, armour, the level it first appears and how to counter it.
- **Tips:** ten tips, including how to play a tower limit in Challenge.

## Levels

- 100 levels in ten sectors of ten (Outskirts, Relay, Foundry, Lattice, Static, Undertow, Spire, Nullfield, Crucible, Core). Each sector has its own colour.
- Clear a level to unlock the next. Stars: 1 for clearing, 2 with the core at 50%+, 3 with it at 90%+.
- Level 1 is 8 waves (about 5 minutes). Levels grow by a wave every two or three levels, reaching 20 waves (10–20 minutes) at level 30.
- Every level has its own map: board size, where the entries and core sit (straight, offset, side edge, core inside the grid, two entries, or a pincer from both sides) and the pylon pattern (scattered, clusters, ridges or open).
- Enemy health rises with the level, new enemy types arrive in the early levels, and adaptive routing starts earlier the further you go.
- From level 4 most levels have a twist: Rich seams, Lean supply, Overdrive, Supply cut (one tower type unavailable), Plated, Fragile core or Cunning.

## Challenge mode

Pick one of 15 maps and a tower limit, then hold 20 waves with every tower unlocked. Wasps (flyers) join from wave 4, Medics from wave 10 and Burrowers from wave 13, with a boss every fifth wave.

| Tower limit | Score |
|---|---|
| 5 towers | × 3 |
| 8 towers | × 2 |
| 12 towers | × 1.5 |
| 16 towers | × 1 |

- Barriers don't count towards the limit; you get 10 of them.
- Selling a tower frees its slot. Upgrades don't use slots.
- The wave card shows towers and Barriers used; at the limit it turns red, and the tower bar shows "Limit" in place of prices.
- Maps: Classic, Labyrinth (spiral rings), Crossfire (four entries), Serpent (switchbacks), Hourglass (one pinch point), Archipelago (pylon islands, two entries), Fortress (walled core, two entries), Rift (diagonal ridge), Orbit (core inside a ring), Split Stream (one long wall, two entries), Canyon (two diagonal walls, a long zigzag), Void Field (void pools you can't build on, though enemies cross them), Warp (a wall splits the board; enemies walk into portal A and out of portal B), Expanse (a bigger 22×13 board with two entries) and Gauntlet (**Expert**: a cramped 16×9 board, three entries, a central core and much tougher enemies). Enemy health is tuned per map so the first fourteen are about equally hard; Gauntlet is meant to be the hardest.
- Your best score is kept for each map and limit, and a game in progress saves like the other modes.

## Classic mode

Switch between **Levels**, **Challenge** and **Classic** at the top of the start screen. Classic is the original game: one fixed map, 20 waves, a boss every fifth wave, and Calm / Standard / Hard (score × 0.75 / × 1 / × 1.5). There's nothing to unlock; it's about the highest score, and your best score is kept for each difficulty. Classic and Levels each keep their own saved game.

## How to play

- Pick a tower from the bottom bar (or press 1–9), then click an empty tile. On a touchscreen, one tap builds it. To check first, press and hold: the tower's range and the new route show under your finger, slide to another tile if you like, and lift to build (slide off the board to cancel).
- The dashed line is the enemies' route. Before you build, the game shows how the route would change ("Route +3"). You can't seal the route completely.
- Kills earn energy. Tap a tower to upgrade it (up to level 3), move it or sell it. Every tower fires at the enemy furthest along the route. Anything built since the last wave refunds in full.
- Press **Launch wave** (or Space) to start. You can call the next wave early for bonus energy.
- From level 6, Darts and Phantoms start routing around your strongest coverage partway through a level; from level 20, every unit does later in the level.
- Every fifth wave and the last wave bring a boss: Bastion (shield), Disruptor from level 8 (switches towers off), Hive from level 15 (releases Swarm units) and Core Breaker from level 25 (all of these).

On iPhone or iPad, open the link in Safari and choose Share → Add to Home Screen to play it full screen like an app. It works in portrait and landscape; if you rotate mid-game, the board turns to fit.

Keys: 1–9 towers, Space launch, U upgrade, M move, Del sell, Esc cancel, P pause, F speed.

## Towers

| Tower | Cost | Role |
|---|---|---|
| Pulse | 50 | Rapid single-target bolts |
| Arc | 90 | Lightning that chains between targets |
| Beam | 120 | Continuous beam that ramps to 3× damage, ignores armour |
| Nova | 140 | Splash shells for groups |
| Stasis | 80 | Slows units and reveals phased Phantoms |
| Rocket | 110 | Homing rockets; full damage to flyers, half to ground units (from level 8) |
| Rail | 160 | Long-range slug that pierces every ground unit in its line (from level 20) |
| Relay | 100 | No attack; boosts towers on the 8 tiles around it (from level 35) |
| Barrier | 12 | Blocks a tile to lengthen the route |

Flyers (Wasps) ignore your maze and fly straight to the core. Rockets hit them in full, Pulse and Arc for half, and other towers can't hit them.

## Enemies

Drone, Dart (fast), Bulwark (armoured), Swarm, Splitter (breaks into Shards), Phantom (phases out of sight), and from v3.0: **Wasp** (flyer, from level 8), **Medic** (heals units near it, from level 20) and **Burrower** (tunnels where nothing can hit it, from level 35). Bosses are listed under How to play.

## Score

| Part | Points |
|---|---|
| Waves held | Wave *n* is worth 100 × *n* (21,000 for 20 waves) |
| Enemies | 2 × the energy each kill paid |
| Core left | 250 per point of core health |
| Early calls | 150 per wave called early |
| Victory | 5,000 |
| Level | × 1 at level 1, rising to × 4 at level 100 |

Progress saves at the start of each wave. Unlocked levels, stars and best scores are kept in the browser's local storage.

## Hosting

Served by GitHub Pages from `main`, root folder. A push to `main` updates the live game within a minute or two.

## Phone layout, offline and version

- On iPhone in portrait the next-wave card is a full-width strip with the route length, and a tapped tower opens a bottom sheet with Upgrade, Move and Refund. Prices are green when you can afford the tower and grey when you can't.
- After a wave is cleared the next one starts by itself after 8 seconds (the Launch button counts down; tap it to start sooner). The countdown holds while you're placing or moving a tower. A "Wave N" card floats over the board as each wave starts.
- No messages pop up on the grid during play; only a refused build (not enough energy, would seal the route) shows one.
- Once opened from GitHub Pages, the game works offline. When you're online it always loads the newest version.
- The version number is at the bottom of the main menu.
- Towers and enemies have dark outlines and less glow, and the board draws at full Retina resolution (3× on iPhone) so pieces stay sharp.
- The sun/moon button in the top bar switches between light and dark mode; the menu's Theme button also offers Auto.
