[![make.fun · best-maze-game-20261212-1200](https://make.fun/badge/best-maze-game-20261212-1200.svg)](https://make.fun/bounty/best-maze-game-20261212-1200)
[![rank](https://make.fun/badge/best-maze-game-20261212-1200/Ruiii-newbie/best-maze-game-20261212-1200/rank.svg)](https://make.fun/bounty/best-maze-game-20261212-1200)
[![reward](https://make.fun/badge/best-maze-game-20261212-1200/Ruiii-newbie/best-maze-game-20261212-1200/reward.svg)](https://make.fun/bounty/best-maze-game-20261212-1200)

# ◆ GEM MAZE — Torchlight Escape ◆

**Collect all the gems, dodge the sentries, and escape before your torch burns out.**

A procedurally generated maze crawler that drops you straight into the action:
glowing gems scattered through dark stone corridors, hooded sentries sweeping
the halls with visible vision cones, a locked golden exit, and a torch whose
light shrinks as it drains.

## How to play

1. You start at the green **START** pad (bottom-left). The golden **EXIT** is top-right — locked.
2. Gather **every gem** in the maze (HUD tracks `GEMS n / total`). The last gem
   forges a key and unlocks the exit.
3. Reach the open exit to clear the level. Each level is a bigger maze with
   more gems and more sentries.
4. **Sentries** patrol between waypoints. Step into a vision cone and the
   warden gets suspicious (`?`), then chases (`!`). A touch costs a heart and
   sends you back to START.
5. Your **torch** is always draining — sprinting burns it faster, and when it
   dies you lose a heart. Drink a potion to refuel it.

## Controls

| Key | Action |
| --- | --- |
| `W A S D` / Arrow keys | Move |
| `SHIFT` (hold) | Sprint — faster, but burns torch |
| `SPACE` | Drink potion (+45 torch) |
| `ENTER` | Continue after level clear / game over |

## Features

- Procedural mazes (recursive backtracker + loop knock-downs for escape routes)
- Sentry AI: waypoint patrols via BFS pathfinding, vision cones, suspicion → chase
- Torchlight radius that shrinks as fuel drains, with flickering flame
- Labelled HUD: gems, torch bar, level, score, hearts + inventory panel
  (keys / potions / gems held) and a live minimap
- Particle bursts on gem pickup, screen shake + red flash on damage,
  invulnerability blink after respawn
- Score: 100/gem, 250 for unlocking the exit, 500 + torch bonus per level
- Zero dependencies — one HTML file, pure canvas

## Run it

```sh
deno run --allow-read --allow-net serve.ts
# → http://localhost:8000
```

Or just open `index.html` in any browser.
