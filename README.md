# HIVEWARD — hex tactics: bees vs wasps

Forecast the waggle, sting by equation.

A complete turn-based tactics game on an 11x8 honeycomb hex grid. Gold bees
defend the hive against dark-red wasps across 9 missions (rout, defend the
Queen, reach the hive gate), with 18 bee classes, 36 skills, 12 wasp types
and 3 bosses with real phase-2 behaviour.

## Systems

- **Waggle Forecast** — the next 3 turns are shown (BLOOM / POLLEN / WIND),
  each with a real effect on healing, accuracy, swarm charge and movement.
- **Sting equation** — every attack previews `HIT% x ATK - ARMOR = DMG`,
  with a LETHAL tag when the sting kills. Click the wasp again to strike.
- **Swarm meter** — stings and kills charge it; skills spend it; at 100 the
  Queen's Call refreshes every bee with +2 MOV and +4 HP.
- **Terrain** — flowers heal and buff, honey slows movement (cost 2), wax
  walls block movement and line of sight, the hive gate is an objective.
- **Turn order** — SPD bar, enemy AI that advances, focuses the Queen and
  the weakest bee, poison/stun/mark/shield status effects.

## Play

Open `game/index.html` in a browser (no network, no build step), or run
`node serve.ts` and visit http://localhost:8080.

- Click a gold bee: blue hexes are moves (number = cost), red hexes are
  sting range. Click a wasp in range for the equation, again to strike.
- Skill buttons spend swarm. `E` end turn, `Q` Queen's Call, `Tab` next
  bee, `M` mission road, `U` class codex, `Esc` back to battle.
- Win by routing the wasps, defending Queen Aurelia, or reaching the gate.
  Lose if the Queen falls. Bosses enter phase 2 at half HP.

## Hand-in

`main.ts` (Node 22, standard library only) copies `game/` and
`screenshots/` to `/output` (or `MAKEFUN_OUTPUT_DIR`) and writes
`dossier.json` via the vendored `vendor/makefun-game.ts`.
