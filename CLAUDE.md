# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Single-file Pac-Man browser game (`pacman.html`). No build system, no dependencies, no framework. Everything — HTML, CSS, and JavaScript — lives in one file.

## Running

Open `pacman.html` directly in a browser. No server needed.

## Architecture

The game is structured as inline `<script>` within the HTML file, organized in this order:

1. **Constants & Map** — `T` (tile size 16px), `COLS`/`ROWS` (28x31), `MAP0` (2D array: 0=empty, 1=wall, 2=pellet, 3=power pellet, 4=ghost house door)
2. **Audio** — Web Audio API synthesizer. `initAudio()` lazily creates AudioContext on first user gesture. Sound functions: `playWaka()`, `playDeath()`, `startSiren(frightened)`, etc.
3. **Movement** — Tile-based with pixel interpolation. Entities have `tx/ty` (tile coords) and `px/py` (pixel coords). Speed=2 divides tile size (16) evenly, ensuring grid alignment. Direction changes and pellet eating only happen at tile centers (`px%T===0 && py%T===0`).
4. **Ghost AI** — `chooseDir(g)` picks direction with minimum distance to target (no reversal except dead-end fallback). `ghostTarget(g)` returns per-ghost targets: Blinky=direct chase, Pinky=4 tiles ahead, Inky=Blinky-relative, Clyde=distance-dependent.
5. **Rendering** — Canvas 2D. `drawMap()` iterates the grid. Pac-Man uses arc with mouth angle. Ghosts use arc+wavy polygon with directional eyes.
6. **Game Loop** — `requestAnimationFrame` loop: `update()` then `draw()`.

### Key design constraints

- `walkable(x, y, eaten)` is the single source of truth for collision — walls (type 1) block everyone, ghost house doors (type 4) block everyone except eaten ghosts.
- All movement speeds must be integer divisors of tile size (16) to prevent alignment drift.
- Pac-Man's `nextDir` buffers input; direction switch applies at next valid tile center.
- Map is initialized via `initMap()` before the game loop starts (critical — empty map crashes `drawMap()`).
