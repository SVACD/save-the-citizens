# Save the Citizens — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a single-file browser game where the player drives a vehicle to rescue citizens from buildings and deliver them to a safe zone before time runs out and bombs destroy everything.

**Architecture:** Single `index.html` with inline CSS and JS. HTML5 Canvas 2D API for all rendering. `requestAnimationFrame` game loop with `update(dt)` / `render()` separation. Single `state` object as source of truth for all game data. Phases: `SAFE` → `BOMBING` → `ENDED`.

**Tech Stack:** Vanilla HTML5, CSS3, JavaScript (ES6+), Canvas 2D API. No external dependencies, no build step.

---

## File Structure

- **Create:** `index.html` — entire game (HTML, CSS, JS all inline, one file)

---

## Task 1: Foundation — Scaffold, Game Loop, Grid

**Files:**
- Create: `index.html`

- [ ] **Step 1: Create `index.html` with HTML structure, CSS, constants, canvas, input handling, game loop, and grid rendering**

Create `index.html` (in the project root `/Users/schoi88/Documents/Work Files/projects/save-the-citizens/`) with the following complete content:

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Save the Citizens</title>
<style>
* { margin: 0; padding: 0; box-sizing: border-box; }
body {
  background: #222;
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 16px;
  font-family: monospace;
}
#hud {
  width: 1200px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  color: #fff;
  font-size: 16px;
  padding: 8px 0;
}
canvas { display: block; border: 1px solid #555; }
#end-screen {
  display: none;
  position: fixed;
  top: 50%; left: 50%;
  transform: translate(-50%, -50%);
  background: rgba(0,0,0,0.9);
  color: #fff;
  padding: 48px 64px;
  text-align: center;
  font-family: monospace;
  border: 2px solid #fff;
  z-index: 10;
}
#end-screen h1 { font-size: 36px; margin-bottom: 24px; letter-spacing: 4px; }
#end-stats { margin: 0 auto 24px; border-collapse: collapse; font-size: 18px; }
#end-stats td { padding: 4px 20px; }
#end-stats td:first-child { text-align: left; }
#end-stats td:last-child { text-align: right; font-weight: bold; }
#restart-btn {
  padding: 10px 32px;
  font-size: 16px;
  font-family: monospace;
  letter-spacing: 2px;
  cursor: pointer;
  background: #fff;
  border: none;
}
</style>
</head>
<body>
<div id="hud">
  <span id="hud-timer">SAFE: 2:00</span>
  <span id="hud-passengers">PASSENGERS: 0/7</span>
  <span id="hud-saved">SAVED: Adults 0 | Children 0</span>
</div>
<canvas id="game" width="1200" height="1200"></canvas>
<div id="end-screen">
  <h1 id="end-title">TIME'S UP</h1>
  <table id="end-stats"></table>
  <button id="restart-btn">RESTART</button>
</div>
<script>
'use strict';

// ── Constants ──────────────────────────────────────────────────────────
const CANVAS_SIZE = 1200;
const CELL = 100;
const GRID_COLOR = '#e7e7e7';

const VEHICLE_W = 30;
const VEHICLE_H = 50;
const VEHICLE_COLOR = '#307900';
const VEHICLE_SPEED = 3;

const BUILDING_COLOR = '#ede8d0';
const SAFE_ZONE_COLOR = '#c8d1b6';
const ENTRY_COLOR = '#00aa00';

const ADULT_COLOR = '#f0b0c8';
const CHILD_COLOR = '#f5cfe0';
const ADULT_SIZE = 6;
const CHILD_SIZE = 4;

const BOMB_WARNING_COLOR = '#c8614a';
const BOMB_WARNING_SIZE = 20;
const BOMB_EXPLOSION_SIZE = 80;
const BOMB_INTERVAL = 4;

const SAFE_PHASE_DURATION  = 120; // seconds
const BOMBING_PHASE_DURATION = 180; // seconds

// ── Canvas ─────────────────────────────────────────────────────────────
const canvas = document.getElementById('game');
const ctx    = canvas.getContext('2d');

// ── Input ──────────────────────────────────────────────────────────────
const keys = new Set();
document.addEventListener('keydown', e => {
  keys.add(e.key);
  if (['ArrowUp','ArrowDown','ArrowLeft','ArrowRight'].includes(e.key)) e.preventDefault();
});
document.addEventListener('keyup', e => keys.delete(e.key));

// ── State ──────────────────────────────────────────────────────────────
let state;

function initState() {
  const buildings = generateBuildings();
  const safeZone  = generateSafeZone();
  const citizens  = generateCitizens(buildings);
  const vehicle   = generateVehicle();
  state = {
    phase: 'SAFE',
    safeTimer:    SAFE_PHASE_DURATION,
    bombingTimer: BOMBING_PHASE_DURATION,
    buildings,
    safeZone,
    citizens,
    vehicle,
    bombs: [],
    animations: [],
    nextBombTimer: BOMB_INTERVAL,
    score: { adultsSaved: 0, childrenSaved: 0, adultsLost: 0, childrenLost: 0 },
    endReason: null
  };
}

// ── World Generation ───────────────────────────────────────────────────
function generateSafeZone() {
  // Fixed at bottom-right: cells (10,10)–(11,11) → pixels (1000,1000)–(1200,1200)
  return { x: 1000, y: 1000, w: 200, h: 200, entryDir: 'left', citizens: [] };
}

function generateBuildings() {
  const MAX_AREA = CANVAS_SIZE * CANVAS_SIZE * 0.30; // 432,000 px²
  const DIRS     = ['top', 'bottom', 'left', 'right'];
  const buildings = [];
  const occupied  = new Set();

  // Reserve safe zone grid cells
  for (let gx = 10; gx < 12; gx++)
    for (let gy = 10; gy < 12; gy++)
      occupied.add(`${gx},${gy}`);

  let totalArea = 0;
  for (let attempt = 0; attempt < 80 && totalArea < MAX_AREA * 0.85; attempt++) {
    const cols = Math.floor(Math.random() * 3) + 1; // 1–3
    const rows = Math.floor(Math.random() * 3) + 1; // 1–3
    const gx   = Math.floor(Math.random() * (12 - cols));
    const gy   = Math.floor(Math.random() * (12 - rows));
    const area = cols * rows * CELL * CELL;
    if (totalArea + area > MAX_AREA) continue;

    let ok = true;
    for (let dx = 0; dx < cols && ok; dx++)
      for (let dy = 0; dy < rows && ok; dy++)
        if (occupied.has(`${gx + dx},${gy + dy}`)) ok = false;
    if (!ok) continue;

    for (let dx = 0; dx < cols; dx++)
      for (let dy = 0; dy < rows; dy++)
        occupied.add(`${gx + dx},${gy + dy}`);

    buildings.push({
      x: gx * CELL, y: gy * CELL,
      w: cols * CELL, h: rows * CELL,
      entryDir: DIRS[Math.floor(Math.random() * 4)],
      citizens: []
    });
    totalArea += area;
  }
  return buildings;
}

function generateCitizens(buildings) {
  const citizens = [];
  buildings.forEach(b => {
    const count = Math.floor(Math.random() * 7) + 2; // 2–8
    for (let i = 0; i < count; i++) {
      const type   = Math.random() < 0.5 ? 'adult' : 'child';
      const margin = 12;
      const x = b.x + margin + Math.random() * (b.w - margin * 2);
      const y = b.y + margin + Math.random() * (b.h - margin * 2);
      const c = { type, x, y, building: b, status: 'waiting', deathTimer: 0 };
      citizens.push(c);
      b.citizens.push(c);
    }
  });
  return citizens;
}

function generateVehicle() {
  return {
    x: 880, y: 1100,
    dir: 'up',
    capacity: Math.floor(Math.random() * 4) + 6, // 6–9
    passengers: [],
    dockTimer: 0,
    dockTarget: null
  };
}

// ── Helpers ────────────────────────────────────────────────────────────
function rectsOverlap(a, b) {
  return a.x < b.x + b.w && a.x + a.w > b.x &&
         a.y < b.y + b.h && a.y + a.h > b.y;
}

function getVehicleHW(dir) {
  return (dir === 'up' || dir === 'down') ? VEHICLE_W / 2 : VEHICLE_H / 2;
}

function getVehicleHH(dir) {
  return (dir === 'up' || dir === 'down') ? VEHICLE_H / 2 : VEHICLE_W / 2;
}

function getVehicleBounds(v) {
  const hw = getVehicleHW(v.dir), hh = getVehicleHH(v.dir);
  return { x: v.x - hw, y: v.y - hh, w: hw * 2, h: hh * 2 };
}

function collidesWithWorld(cx, cy, hw, hh) {
  if (cx - hw < 0 || cx + hw > CANVAS_SIZE) return true;
  if (cy - hh < 0 || cy + hh > CANVAS_SIZE) return true;
  const r = { x: cx - hw, y: cy - hh, w: hw * 2, h: hh * 2 };
  return state.buildings.some(b => rectsOverlap(r, b));
}

function getEntryMidpoint(zone) {
  const { x, y, w, h, entryDir } = zone;
  if (entryDir === 'top')    return { ex: x + w / 2, ey: y };
  if (entryDir === 'bottom') return { ex: x + w / 2, ey: y + h };
  if (entryDir === 'left')   return { ex: x,         ey: y + h / 2 };
  /* right */                return { ex: x + w,     ey: y + h / 2 };
}

// Vehicle must face TOWARD the entry (if entry is on 'bottom', vehicle approaches from below → faces 'up')
function isNearEntry(vehicle, zone) {
  const approachDir = { top: 'down', bottom: 'up', left: 'right', right: 'left' };
  if (vehicle.dir !== approachDir[zone.entryDir]) return false;
  const { ex, ey } = getEntryMidpoint(zone);
  return Math.hypot(vehicle.x - ex, vehicle.y - ey) < 45;
}

// ── Update ─────────────────────────────────────────────────────────────
function update(dt) {
  if (state.phase === 'ENDED') return;
  updateVehicle(dt);
  updateDocking(dt);
  updateAnimations(dt);
  updateDeaths(dt);
  updateBombs(dt);
  updatePhase(dt);
  updateHUD();
}

function updateVehicle(dt) {
  const v = state.vehicle;
  let dx = 0, dy = 0;
  if (keys.has('ArrowUp'))    { dy = -1; v.dir = 'up'; }
  if (keys.has('ArrowDown'))  { dy =  1; v.dir = 'down'; }
  if (keys.has('ArrowLeft'))  { dx = -1; v.dir = 'left'; }
  if (keys.has('ArrowRight')) { dx =  1; v.dir = 'right'; }
  if (dx === 0 && dy === 0) return;

  const hw = getVehicleHW(v.dir), hh = getVehicleHH(v.dir);
  const nx = v.x + dx * VEHICLE_SPEED;
  const ny = v.y + dy * VEHICLE_SPEED;
  if (!collidesWithWorld(nx, v.y, hw, hh)) v.x = nx;
  if (!collidesWithWorld(v.x, ny, hw, hh)) v.y = ny;
}

function updateDocking(dt) {
  const v = state.vehicle;
  // Don't trigger docking while a boarding/unloading animation is in progress
  if (state.animations.length > 0) {
    v.dockTimer = 0;
    v.dockTarget = null;
    return;
  }

  const zones = [...state.buildings, state.safeZone];
  let nearZone = null;
  for (const zone of zones) {
    if (isNearEntry(v, zone)) { nearZone = zone; break; }
  }

  if (nearZone) {
    v.dockTimer += dt;
    v.dockTarget = nearZone;
    if (v.dockTimer >= 1.0) {
      v.dockTimer  = 0;
      v.dockTarget = null;
      triggerDock(nearZone);
    }
  } else {
    v.dockTimer  = 0;
    v.dockTarget = null;
  }
}

function updateAnimations(dt) {
  state.animations = state.animations.filter(anim => {
    anim.elapsed += dt;
    const t = Math.min(anim.elapsed / anim.duration, 1);
    anim.citizen.x = anim.fromX + (anim.toX - anim.fromX) * t;
    anim.citizen.y = anim.fromY + (anim.toY - anim.fromY) * t;
    return anim.elapsed < anim.duration;
  });
}

function updateDeaths(dt) {
  state.citizens.forEach(c => {
    if (c.status !== 'dying') return;
    c.deathTimer -= dt;
    if (c.deathTimer <= 0) c.status = 'dead';
  });
}

function updateBombs(dt) {
  if (state.phase !== 'BOMBING') return;

  state.nextBombTimer -= dt;
  if (state.nextBombTimer <= 0) {
    state.nextBombTimer = BOMB_INTERVAL + (Math.random() - 0.5) * 2;
    spawnBomb();
  }

  state.bombs = state.bombs.filter(bomb => {
    bomb.timer += dt;
    if (bomb.phase === 'warning' && bomb.timer >= 1.0) {
      bomb.phase = 'exploding';
      bomb.timer = 0;
      triggerExplosion(bomb);
    }
    return !(bomb.phase === 'exploding' && bomb.timer >= 1.0);
  });
}

function updatePhase(dt) {
  if (state.phase === 'SAFE') {
    state.safeTimer -= dt;
    if (state.safeTimer <= 0) {
      state.phase = 'BOMBING';
      state.nextBombTimer = BOMB_INTERVAL;
    }
  } else if (state.phase === 'BOMBING') {
    state.bombingTimer -= dt;
    if (state.bombingTimer <= 0) endGame('timeout');
  }
}

function updateHUD() {
  const timerEl = document.getElementById('hud-timer');
  const passEl  = document.getElementById('hud-passengers');
  const savedEl = document.getElementById('hud-saved');
  const v  = state.vehicle;
  const sc = state.score;

  if (state.phase === 'SAFE') {
    const t = Math.max(0, Math.ceil(state.safeTimer));
    timerEl.textContent = `SAFE: ${Math.floor(t / 60)}:${String(t % 60).padStart(2, '0')}`;
    timerEl.style.color = '#fff';
  } else if (state.phase === 'BOMBING') {
    const t = Math.max(0, Math.ceil(state.bombingTimer));
    timerEl.textContent = `BOMBING: ${Math.floor(t / 60)}:${String(t % 60).padStart(2, '0')}`;
    timerEl.style.color = '#ff4444';
  }

  passEl.textContent  = `PASSENGERS: ${v.passengers.length}/${v.capacity}`;
  savedEl.textContent = `SAVED: Adults ${sc.adultsSaved} | Children ${sc.childrenSaved}`;
}

// ── Actions ────────────────────────────────────────────────────────────
function triggerDock(zone) {
  if (zone === state.safeZone) unloadPassengers();
  else boardFromBuilding(zone);
}

function boardFromBuilding(building) {
  const v     = state.vehicle;
  const space = v.capacity - v.passengers.length;
  if (space <= 0) return;

  const waiting = building.citizens.filter(c => c.status === 'waiting');
  const toBoard = waiting.slice(0, space);
  if (toBoard.length === 0) return;

  toBoard.forEach((c, i) => {
    building.citizens = building.citizens.filter(x => x !== c);
    c.status   = 'onboard';
    c.building = null;
    v.passengers.push(c);
    state.animations.push({
      citizen: c,
      fromX: c.x, fromY: c.y,
      toX: v.x + (Math.random() - 0.5) * 10,
      toY: v.y + (Math.random() - 0.5) * 10,
      elapsed: 0,
      duration: 0.15 + i * 0.08
    });
  });
}

function unloadPassengers() {
  const v  = state.vehicle;
  const sz = state.safeZone;
  if (v.passengers.length === 0) return;

  v.passengers.forEach((c, i) => {
    c.status = 'saved';
    state.score.adultsSaved   += c.type === 'adult' ? 1 : 0;
    state.score.childrenSaved += c.type === 'child'  ? 1 : 0;
    state.animations.push({
      citizen: c,
      fromX: v.x, fromY: v.y,
      toX: sz.x + 20 + Math.random() * (sz.w - 40),
      toY: sz.y + 20 + Math.random() * (sz.h - 40),
      elapsed: 0,
      duration: 0.15 + i * 0.08
    });
  });

  v.passengers = [];
  v.capacity   = Math.floor(Math.random() * 4) + 6; // re-randomize 6–9
}

function spawnBomb() {
  const margin = BOMB_EXPLOSION_SIZE;
  const x = margin + Math.random() * (CANVAS_SIZE - margin * 2);
  const y = margin + Math.random() * (CANVAS_SIZE - margin * 2);
  state.bombs.push({ x, y, phase: 'warning', timer: 0 });
}

function triggerExplosion(bomb) {
  const r  = BOMB_EXPLOSION_SIZE / 2;
  const bx = bomb.x - r, by = bomb.y - r;
  const bombRect = { x: bx, y: by, w: BOMB_EXPLOSION_SIZE, h: BOMB_EXPLOSION_SIZE };

  // Kill citizens in explosion zone (not on board / already dying / saved)
  state.citizens.forEach(c => {
    if (c.status === 'onboard' || c.status === 'saved' ||
        c.status === 'dying'   || c.status === 'dead') return;
    if (c.x >= bx && c.x <= bx + BOMB_EXPLOSION_SIZE &&
        c.y >= by && c.y <= by + BOMB_EXPLOSION_SIZE) {
      c.status     = 'dying';
      c.deathTimer = 2;
      state.score.adultsLost   += c.type === 'adult' ? 1 : 0;
      state.score.childrenLost += c.type === 'child'  ? 1 : 0;
    }
  });

  // Check vehicle hit
  if (rectsOverlap(getVehicleBounds(state.vehicle), bombRect)) {
    state.vehicle.passengers.forEach(p => {
      state.score.adultsLost   += p.type === 'adult' ? 1 : 0;
      state.score.childrenLost += p.type === 'child'  ? 1 : 0;
    });
    endGame('destroyed');
  }
}

function endGame(reason) {
  state.phase     = 'ENDED';
  state.endReason = reason;
  showEndScreen();
}

// ── Render ─────────────────────────────────────────────────────────────
function render() {
  ctx.clearRect(0, 0, CANVAS_SIZE, CANVAS_SIZE);
  ctx.fillStyle = '#fff';
  ctx.fillRect(0, 0, CANVAS_SIZE, CANVAS_SIZE);

  renderBuildings();
  renderSafeZone();
  renderGrid();
  renderCitizens();
  renderVehicle();
  renderBombs();
}

function renderGrid() {
  ctx.strokeStyle = GRID_COLOR;
  ctx.lineWidth   = 1;
  for (let i = 0; i <= CANVAS_SIZE; i += CELL) {
    ctx.beginPath(); ctx.moveTo(i, 0);          ctx.lineTo(i, CANVAS_SIZE); ctx.stroke();
    ctx.beginPath(); ctx.moveTo(0, i);          ctx.lineTo(CANVAS_SIZE, i); ctx.stroke();
  }
}

function renderBuildings() {
  state.buildings.forEach(b => {
    ctx.fillStyle = BUILDING_COLOR;
    ctx.fillRect(b.x, b.y, b.w, b.h);
    renderEntryLine(b);
  });
}

function renderSafeZone() {
  const sz = state.safeZone;
  ctx.fillStyle = SAFE_ZONE_COLOR;
  ctx.fillRect(sz.x, sz.y, sz.w, sz.h);
  renderEntryLine(sz);
}

function renderEntryLine(zone) {
  const { ex, ey } = getEntryMidpoint(zone);
  const HALF = 20;
  ctx.strokeStyle = ENTRY_COLOR;
  ctx.lineWidth   = 2;
  ctx.beginPath();
  if (zone.entryDir === 'top' || zone.entryDir === 'bottom') {
    ctx.moveTo(ex - HALF, ey); ctx.lineTo(ex + HALF, ey);
  } else {
    ctx.moveTo(ex, ey - HALF); ctx.lineTo(ex, ey + HALF);
  }
  ctx.stroke();
}

function renderCitizens() {
  state.citizens.forEach(c => {
    if (c.status === 'dead' || c.status === 'onboard') return;

    const size = c.type === 'adult' ? ADULT_SIZE : CHILD_SIZE;
    if (c.status === 'dying') {
      ctx.globalAlpha = Math.max(0, c.deathTimer / 2);
      ctx.fillStyle   = '#222';
    } else {
      ctx.fillStyle = c.type === 'adult' ? ADULT_COLOR : CHILD_COLOR;
    }
    ctx.fillRect(c.x - size / 2, c.y - size / 2, size, size);
    ctx.globalAlpha = 1;
  });
}

function renderVehicle() {
  if (state.phase === 'ENDED') return;
  const v   = state.vehicle;
  const ROT = { up: 0, right: Math.PI / 2, down: Math.PI, left: -Math.PI / 2 };

  ctx.save();
  ctx.translate(v.x, v.y);
  ctx.rotate(ROT[v.dir]);

  // Vehicle body
  ctx.fillStyle = VEHICLE_COLOR;
  ctx.fillRect(-VEHICLE_W / 2, -VEHICLE_H / 2, VEHICLE_W, VEHICLE_H);

  // Passenger dots inside vehicle (2 columns, multiple rows)
  v.passengers.forEach((p, i) => {
    const col = i % 2, row = Math.floor(i / 2);
    const px  = -7 + col * 9;
    const py  = -18 + row * 9;
    const s   = p.type === 'adult' ? 5 : 3;
    ctx.fillStyle = p.type === 'adult' ? ADULT_COLOR : CHILD_COLOR;
    ctx.fillRect(px - s / 2, py - s / 2, s, s);
  });

  ctx.restore();

  // Docking progress bar (drawn in world space, above vehicle)
  if (v.dockTimer > 0) {
    const barW = 32, barH = 4;
    const bx   = v.x - barW / 2;
    const by   = v.y - 38;
    ctx.fillStyle = '#333';
    ctx.fillRect(bx, by, barW, barH);
    ctx.fillStyle = '#00cc44';
    ctx.fillRect(bx, by, barW * v.dockTimer, barH);
  }
}

function renderBombs() {
  state.bombs.forEach(bomb => {
    if (bomb.phase === 'warning') {
      ctx.fillStyle = BOMB_WARNING_COLOR;
      ctx.fillRect(
        bomb.x - BOMB_WARNING_SIZE / 2, bomb.y - BOMB_WARNING_SIZE / 2,
        BOMB_WARNING_SIZE, BOMB_WARNING_SIZE
      );
    } else if (bomb.phase === 'exploding') {
      // Outer blast radius (faded)
      ctx.globalAlpha = 0.25;
      ctx.fillStyle   = BOMB_WARNING_COLOR;
      ctx.fillRect(
        bomb.x - BOMB_EXPLOSION_SIZE / 2, bomb.y - BOMB_EXPLOSION_SIZE / 2,
        BOMB_EXPLOSION_SIZE, BOMB_EXPLOSION_SIZE
      );
      ctx.globalAlpha = 1;
      // Inner impact square
      ctx.fillStyle = BOMB_WARNING_COLOR;
      ctx.fillRect(
        bomb.x - BOMB_WARNING_SIZE / 2, bomb.y - BOMB_WARNING_SIZE / 2,
        BOMB_WARNING_SIZE, BOMB_WARNING_SIZE
      );
    }
  });
}

// ── End Screen ─────────────────────────────────────────────────────────
function showEndScreen() {
  const sc = state.score;
  document.getElementById('end-title').textContent =
    state.endReason === 'destroyed' ? 'GAME OVER' : "TIME'S UP";
  document.getElementById('end-stats').innerHTML = `
    <tr><td>Adults saved:</td><td>${sc.adultsSaved}</td></tr>
    <tr><td>Adults lost:</td><td>${sc.adultsLost}</td></tr>
    <tr><td>Children saved:</td><td>${sc.childrenSaved}</td></tr>
    <tr><td>Children lost:</td><td>${sc.childrenLost}</td></tr>
  `;
  document.getElementById('end-screen').style.display = 'block';
}

document.getElementById('restart-btn').addEventListener('click', () => {
  document.getElementById('end-screen').style.display = 'none';
  startGame();
});

// ── Game Loop ──────────────────────────────────────────────────────────
let lastTime = 0;

function loop(ts) {
  const dt = Math.min((ts - lastTime) / 1000, 0.05); // cap at 50ms to handle tab-switch spikes
  lastTime = ts;
  update(dt);
  render();
  requestAnimationFrame(loop);
}

function startGame() {
  initState();
  lastTime = performance.now();
  requestAnimationFrame(loop);
}

startGame();
</script>
</body>
</html>
```

- [ ] **Step 2: Verify full game in browser**

Open `index.html` in any modern browser. Verify all of the following:

**Visual:**
- White 1200×1200 canvas, light grey grid lines every 100px
- Beige buildings scattered across the grid, each with a short green line on one edge
- Green-tinted safe zone in bottom-right corner with a green entry line on its left edge
- Pink/light-pink citizen dots visible inside buildings
- Green vehicle rectangle near the safe zone

**HUD:**
- `SAFE: 2:00` timer counting down
- `PASSENGERS: 0/7` (or similar capacity)
- `SAVED: Adults 0 | Children 0`

**Vehicle movement:**
- Arrow keys move the vehicle; it rotates to face the direction of movement
- Vehicle cannot move through buildings or out of the canvas boundary
- Slides along building walls instead of stopping completely

**Docking:**
- Approach a building's green entry line facing toward it → green progress bar appears above vehicle → after 1 second, citizen dots animate toward vehicle → passenger count increases in HUD
- Approach safe zone entry line facing right (toward it) → after 1 second, passenger dots animate into safe zone → saved count increases, vehicle capacity re-randomizes

**Phase transition:**
- After 2 minutes, HUD timer switches to red `BOMBING: 3:00`
- Red terracotta squares appear at random positions; 1 second later each explodes (faded large square)
- Citizen dots near explosions turn dark and fade out

**Game over:**
- Drive vehicle into an explosion zone → end screen appears with `GAME OVER` and stats
- Let bombing timer expire → `TIME'S UP` with stats
- Restart button resets the game

- [ ] **Step 3: Initialize git and commit**

```bash
cd "/Users/schoi88/Documents/Work Files/projects/save-the-citizens"
git init
git add index.html docs/
git commit -m "feat: complete Save the Citizens browser game"
```

Expected output: commit with `index.html` and spec/plan docs.
