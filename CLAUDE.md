# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Single-file browser game: `index.html` contains all HTML, CSS, and JavaScript — no build step, no dependencies, no package manager.

To run: `open index.html`

## Architecture

Everything lives in one `<script>` block inside `index.html`, organized in sections:

- **State** — game state enum (`STATES`), score, lives, level
- **Input** — `keys` object updated by keydown/keyup; `onKey()` handles state transitions
- **Audio** — Web Audio API engine; lazy `AudioContext` init; looping sounds (`thrustSoundNode`, `ufoSoundNode`) stored as module-level vars so they can be stopped; one-shot sounds create/destroy nodes inline
- **Ship / Bullets / Asteroids / UFO** — plain objects, spawned by factory functions
- **Game Logic** — `startGame()`, `nextLevel()`, `killShip()`
- **Update** — single `update(dt)` called each frame; collision detection inline; `dt` is frame-time multiplier (target 60 fps = 1.0)
- **Draw** — separate `draw*` functions per entity; `drawPoly()` is the shared polygon renderer
- **Game Loop** — `requestAnimationFrame` loop; title screen animates background asteroids without running game logic

## Key conventions

- All coordinates wrap via `wrap(val, max)` — entities teleport across screen edges
- Asteroid sizes: index 0 = large (r=45), 1 = medium (r=25), 2 = small (r=12); destroying spawns 2 children at `sizeIndex+1`
- `ship.invincible` counts down in frames; ship flickers when > 0
- UFO: `ufo.small` = true at level ≥ 3 (smaller, faster, aims at player)
- Audio nodes must be started/stopped symmetrically — always call `stopThrustSound()` / `stopUfoSound()` before nulling the entity or changing state
