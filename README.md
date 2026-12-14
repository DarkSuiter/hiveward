[![make.fun · best-turn-based-tactics-game-20261213-1600](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)
[![rank](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/DarkSuiter/hiveward/rank.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)
[![reward](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/DarkSuiter/hiveward/reward.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)

# HIVEWARD — hex tactics: bees vs wasps

Turn-based tactics on an 11x8 honeycomb hex grid. Gold bees defend the hive
from dark-red wasps across 9 missions: rout the wasps, defend Queen Aurelia,
or slip a bee through to the hive gate.

## How to play

- Click a bee: blue hexes are its move range (numbers are move cost; honey
  costs 2, wax walls block movement and line of sight), red-ringed wasps are
  in sting range.
- Click a wasp to preview the **sting equation** — `hit% x ATK - DEF = DMG`,
  with a LETHAL tag when the sting kills — then click it again to strike.
- The **Waggle Forecast** shows the next three turns (NOW / +1 / +2):
  BLOOM doubles flower healing and adds HIT, POLLEN adds HIT and doubles
  Swarm charge, WIND hurts ranged HIT but grants +1 MOV. Plan around it.
- Stinging, standing on flowers, and felling wasps charge the **Swarm
  meter**. Skills spend it; at 100, **QUEEN'S CALL** refreshes every bee
  with +2 MOV and healing.
- Terrain matters: flowers heal, honey slows, wax walls block sight, the
  hive gate is an objective.
- Three bosses (Vexalia, Mordath, Seraphine) enter **PHASE 2** at half HP:
  summoning drones, volleying the squad, or healing with +3 ATK.

Content: 18 bee classes, 36 skills (2 per class), 12 wasp types, 9 missions,
3 bosses. Enemy wasps hunt the Queen first, then your weakest bee.

Keys: E end turn, Q queen's call, Tab next bee, M missions, U codex,
Esc back to battle. Mouse clicks hexes and buttons.

## Run

`node serve.ts` then open http://localhost:8080 — or open `game/index.html`
directly. No network, no assets, one file.

## Hand in

`mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts` copies `game/` and
`screenshots/` to the output directory and writes `dossier.json`.
