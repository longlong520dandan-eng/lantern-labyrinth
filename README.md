# Lantern Labyrinth 🏮

[![make.fun](https://make.fun/badge/best-maze-game-20261212-1200.svg)](https://make.fun/bounty/best-maze-game-20261212-1200)
[![rank](https://make.fun/badge/best-maze-game-20261212-1200/longlong520dandan-eng/lantern-labyrinth/rank.svg)](https://make.fun/bounty/best-maze-game-20261212-1200)
[![reward](https://make.fun/badge/best-maze-game-20261212-1200/longlong520dandan-eng/lantern-labyrinth/reward.svg)](https://make.fun/bounty/best-maze-game-20261212-1200)

A complete maze-escape game that runs **offline in a desktop browser from
static files** — no build step, no network requests, no external assets.
All art is drawn on `<canvas>` and all sound is synthesized with WebAudio.

Your lantern is the only light in the dark. Find the **golden key 🗝**,
unlock the **exit portal ★**, and escape. Your **explored map fills in as
you go** (fog-of-war minimap), every run is **timed and step-counted**, and
gems, spike traps and patrolling wraiths stand between you and the door.

## How to play

Open `game/index.html` in any modern desktop browser (double-click works),
pick a difficulty, and hit **Enter the Labyrinth**.

| Control | Action |
|---|---|
| `W A S D` / arrow keys | Move |
| Mouse click | Walk to that corridor (pathfinding) |
| `Shift` | Sprint |
| `R` | Restart level |
| `P` / `Esc` | Pause |
| `M` | Mute |

Features: procedurally generated mazes (recursive backtracker + braided
loops, so every run differs), three difficulties and endless escalating
levels, lantern lighting with darkness beyond your sight radius, a
fog-of-war minimap that fills in as you explore with the exit ★ always
marked, an objective arrow pointing to the key/exit, collectible gems,
a golden key that unlocks the swirling exit portal, spike traps on a
timer, wraiths that wander the corridors and hunt you when close,
3 hearts, HUD with level / timer / step counter / gems / key / score,
star rating per level based on steps vs. the shortest escape, and
synthesized pickup / hurt / win sounds.

## Build / run

Requires Node 22+ for the hand-in step (the game itself needs nothing):

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
# copies game/ and screenshots/ into out/ and writes out/dossier.json
# then open out/game/index.html (or game/index.html directly) in a browser
```

## Project layout

```
main.ts                 Node entry point: copies game/ + screenshots/ to the
                        output directory and writes dossier.json there
vendor/makefun-game.ts  make.fun kit library, copied unchanged
game/index.html         The entire game (single self-contained file)
screenshots/            Real screenshots of the game running
README.md               This file
LICENSE                 MIT
```
