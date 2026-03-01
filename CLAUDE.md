# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running the Games

No build step — open any `.html` file directly in a browser:

```bash
start tictactoe.html
start shooter.html
```

There are no dependencies, no package manager, no server required.

## Git & GitHub

```bash
# Commit
git add <file> && git commit -m "message"

# Push
git push

# Create a GitHub PR or repo (gh CLI is NOT on the bash PATH — use full path)
GH="/c/Program Files/GitHub CLI/gh.exe"
"$GH" <command>
```

- Remote: `https://github.com/david-william-johns/Project01` (branch `master`)
- `.claude/` is gitignored; never commit it

## Project Conventions

**Every file is a single self-contained `.html`** — all CSS in `<style>`, all JS in `<script>`, no external assets or imports.

**Neon color palette** (shared across all files):
| Variable | Hex | Use |
|---|---|---|
| BG | `#1a1a2e` | Page/canvas background |
| PANEL | `#0f3460` | UI panels, borders |
| RED | `#e94560` | Danger, X player, enemies |
| CYAN | `#a8dadc` | Player, primary UI |
| GOLD | `#f5a623` | Score, highlights |
| GREEN | `#00ff88` | Health bars, success |

**Neon glow pattern** — apply to any canvas drawing that needs a glow effect:
```js
ctx.shadowBlur = 20;
ctx.shadowColor = '#a8dadc';
// draw shape
ctx.shadowBlur = 0;
```

In `shooter.html` this is wrapped in the `drawGlow(color, blur, fn)` utility.

## shooter.html Architecture

The file is structured in 13 numbered sections (each marked with a comment banner):

1. **Constants & Config** — canvas size (900×600), `C` color object, `WEAPONS` array (5 tiers), speed constants
2. **Utility Functions** — `dist`, `angleTo`, `clamp`, `rnd`, `circleCollide`, `spawnEdgePos`, `drawGlow`
3. **Input Manager** — `keys{}` (keyboard) and `mouse{x,y,down}` globals, populated by window/canvas event listeners
4. **Star Background** — 3-layer parallax; stars move downward and wrap; `updateStars()` / `drawStars()`
5. **Particle System** — flat `particles[]` pool; `spawnParticles()` for explosions, `spawnTrail()` for bullet/engine trails
6. **Bullet class** — handles `single`, `triple`, `bounce` (wall-ricochets, decrements counter), and `mega` (penetrating) types; `owner` tag (`'player'`|`'enemy'`) used for collision routing
7. **Enemy classes** — `Enemy` base → `Drone`, `Scout`, `Turret`, `Tank`; `Turret` and `Tank` return new `Bullet` instances from their `update()` method; `Boss` extends `Enemy` with 3 HP-threshold phases
8. **Player class** — arrow-key movement, mouse-aim (`Math.atan2`), weapon tier index into `WEAPONS[]`, auto-fire via `Date.now()` delta
9. **Boss class** — phase 1: circular spray; phase 2: aimed spread + ring; phase 3: full barrage; moves toward a randomly re-chosen target every 120 frames
10. **Level Manager** — `LEVEL_DEFS[5]` array; each entry has `waves[]` (type, count, delay in frames), `weaponReward` (index into `WEAPONS`), and `rewardName`
11. **HUD** — drawn over the canvas; top bar (hearts, score, level) and bottom bar (weapon name + star rating, boss HP bar)
12. **Game State Machine** — `STATE` enum: `MENU → PLAYING → LEVEL_COMPLETE → PLAYING` (loops levels 1–5) or `GAME_OVER` / `WIN`; state transitions driven by canvas click and `keydown`
13. **Main Loop** — single `requestAnimationFrame` loop calling `updateStars`, `updateParticles`, then the active state's update+draw functions

**Collision model:** circle–circle (`circleCollide`). Radii: Player 12, Drone 10, Scout 8, Turret 15, Tank 20, Boss 35.

**Wave spawning:** `game.frameCount - game.levelStartFrame` is compared against each wave's `delay`; enemies trickle in rather than spawning all at once. Boss is added to both `game.enemies[]` and `game.bossEnemy` (the latter drives the HUD boss bar).

**Mega beam penetration:** tracks already-hit enemies in `bullet.hitEnemies` (a `Set` of enemy indices); indices are adjusted when enemies are removed mid-loop.
