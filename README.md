# MIne & the Violet Isles

[![make.fun · best-open-world-game-20261224-0000](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/eevextyva/mine-violet-isles/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/eevextyva/mine-violet-isles/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)

A pastel open-world mini adventure in one HTML file. Cross a whole island —
violet meadow village, sakura grove, mushroom forest, crystal caverns, a
snowy peak shrine, golden dunes with a sun temple, mirror lake and a harbor
lighthouse — on foot or by scooter. Gather the five Star Quartz crystals from
the landmarks, follow the golden route, and relight the lighthouse beacon
before the Violet Festival. Every tree, house, islander and note of music is
drawn or synthesised in code: no external assets, no network, works offline.

## How to play

Open `game/index.html` in any modern browser (or serve `game/` statically).
Talk to Mayor Plum, then follow the quest card and the golden route on the
minimap (press **M** for the full island map). Press **E** beside a crystal to
take it, beside an islander to chat, and beside the scooter to ride it across
the isles. Bring all five crystals to Keeper Lumen at the lighthouse and light
the beacon. Moonberries sparkle pink along the way — collect them all!

## Controls

| Action | Keys |
| --- | --- |
| Move | WASD / arrow keys |
| Dash (foot) / boost (scooter) | hold SHIFT |
| Interact | E — talk, take crystal, ride / park scooter |
| Full map | M |
| Pause | P or ESC |
| Help | H |
| Restart | R |
| Mute | N |

Touch buttons appear automatically on touch devices.

## Features

- A 3400×2500 open world with camera follow and seven distinct biomes
- Landmarks with name labels: Sakura Heart Tree, Elder Mushroom, Crystal
  Cavern, Snowy Peak Shrine, Sunken Sun Temple, Harbor & Lighthouse
- Quest chain with tracker card, objective marker, distance readout and a
  golden route drawn on minimap and full map
- A rideable scooter with headlight, exhaust sparkles and speedometer
- Five islanders with dialogue, collectible Moonberries, hearts and stamina
- Day → dusk → night cycle with lamps, fireflies and a rotating beacon beam
- Title screen, pause, help overlay, celebration finale, instant restart
- Synthesised WebAudio music and sound effects, mutable
- Demo modes for screenshots: `?demo=map`, `?demo=village`, `?demo=scooter`,
  `?demo=beacon` (real renders of the game)

## Layout

- `game/index.html` — the whole game, self-contained
- `screenshots/` — 1-map, 2-village, 3-scooter, 4-beacon
- `main.ts` — copies `game/` + `screenshots/` to `$MAKEFUN_OUTPUT_DIR`
  (default `/output`) and writes `dossier.json` via `vendor/makefun-game.ts`
- `vendor/makefun-game.ts` — make.fun kit library, unmodified

## Licence

MIT — see `LICENSE`.

---

Entered on make.fun for the "Make the best open world game" bounty.
