# Save the Citizens — Game Design Spec
**Date:** 2026-03-29

---

## Overview

A top-down 2D browser game where the player drives a vehicle to rescue citizens from buildings and deliver them to a safe zone before time runs out and bombs destroy everything. Goal: save as many adults and children as possible within the time limit.

---

## Technical Architecture

- **Single file:** `index.html` with inline `<script>` and `<style>`
- **Rendering:** HTML5 Canvas 2D API, 1200×1200px game area
- **Game loop:** `requestAnimationFrame` driving `update(dt)` + `render()` at ~60fps
- **Input:** `keydown`/`keyup` listeners populate a `keys` set; `update()` reads it each frame
- **State:** Single `GameState` object — phase, timer, vehicle, buildings, people, bombs, score
- **Game phases:** `SAFE` → `BOMBING` → `ENDED`
- **No external dependencies**

---

## World & Grid

- Canvas: 1200×1200px
- Grid: 100×100px cells, 1px lines, color `#e7e7e7`
- Total cells: 12×12 = 144 cells

---

## Buildings

- Generated randomly at game start
- Position snapped to 100px grid, size 1–3 cells wide × 1–3 cells tall
- Color: `#ede8d0`
- Combined total area ≤ 30% of game area (≤ 432,000px²)
- No overlap between buildings or with the safe zone
- Each building contains 2–8 citizens (random mix of adults and children), shown as dots inside
- Buildings are not destroyed by bombs
- Each building has one **enter/exit point**: a green line (`#00aa00`, 2px) centered on one side, marking where the vehicle can dock

---

## Safe Zone

- Fixed position: bottom-right area of the game area
- Size: ~2×2 grid cells (200×200px)
- Color: `#c8d1b6`
- Has a green enter/exit line like buildings
- Citizens dropped here are counted as saved
- After each successful drop-off, the vehicle's capacity is re-randomized (6–9)

---

## Vehicle

- Size: 30×50px, color `#307900`
- Starts near the safe zone at game start
- Controlled by arrow keys (up / down / left / right)
- Rotates to face movement direction (30px side is front when facing up/down)
- Speed: 3px/frame (~180px/s at 60fps)
- Collision: cannot overlap buildings or leave the 1200×1200 boundary; slides along walls (blocking axis only)
- Capacity: randomly assigned at game start, re-randomized after each safe zone drop-off. Range: 6–9 passengers
- If hit by a bomb explosion: game over immediately; all passengers counted as lost

---

## Boarding & Unloading Mechanic

1. Vehicle drives to a building's or safe zone's green entry line and faces into it
2. A 1-second countdown begins; a small progress indicator shows on the vehicle
3. Moving away resets the countdown
4. **Boarding (building):** after 1s, people board one by one up to remaining capacity. Animated as dots moving from building toward vehicle
5. **Unloading (safe zone):** after 1s, passengers disembark one by one. Animated as dots moving from vehicle toward safe zone. After unloading completes, vehicle capacity is re-randomized (6–9)

---

## Citizens

| Type  | Size   | Color     |
|-------|--------|-----------|
| Adult | 6×6px  | `#f0b0c8` |
| Child | 4×4px  | `#f5cfe0` |

- Distributed randomly across buildings at game start
- Visible as dots inside buildings
- Boarded passengers are safe from bomb explosions
- **Death:** citizens in a bomb's explosion radius turn black (`#222222`) and disappear after 2 seconds
- Score tracked per type: adults saved, children saved, adults lost, children lost

---

## Bombing Phase

- **Phase 1 (SAFE):** 0–2 minutes, no bombing
- **Phase 2 (BOMBING):** 2–5 minutes, bombs drop every ~4 seconds at random positions
- **Game ends** after 3 minutes of bombing (5 minutes total) or when the vehicle is destroyed

### Bomb Sequence

1. **First impact (warning):** 20×20px solid square, color `#c8614a`, appears at random location
2. **1 second later — explosion:** the impact square remains; a larger ~80×80px square (same color, ~0.25 opacity) appears centered on impact point
3. Both shapes remain visible for ~1 second then disappear
4. **Kill zone:** the 80×80px outer square. Any people or the vehicle within it at explosion time are hit
5. Multiple bombs can be active simultaneously

---

## HUD

Displayed at the top of the screen:

- **Phase 1:** `SAFE: 1:45` (countdown to bombing)
- **Phase 2:** `BOMBING: 2:33` (countdown to game end, red text)
- `PASSENGERS: 3/7` — current / capacity
- `SAVED: Adults 4 | Children 2` — running tally

---

## End Screen

Overlaid on canvas when the game ends (time up or vehicle destroyed):

- Title: `GAME OVER` (vehicle destroyed) or `TIME'S UP` (timer expired)
- Stats:
  - Adults saved / Adults lost
  - Children saved / Children lost
- **Restart** button — resets all state and starts a new game

---

## Game Flow Summary

```
Start
 └─ Generate buildings + citizens + vehicle placement
    └─ SAFE phase (2 min): player picks up and delivers citizens
       └─ BOMBING phase (3 min): bombs drop every ~4s
          ├─ Vehicle hit → GAME OVER
          └─ Timer expires → TIME'S UP
             └─ End screen with stats + restart
```
