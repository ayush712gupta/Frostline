![Frostline Cover](https://i.postimg.cc/0NyZMRng/frostline-cover.jpg)

# Frostline · Offline Edition

**Operation Whiteout — Northwatch Arctic Division (`Kestrel Ridge · 3,420 M ASL`)**

A zero-dependency, single-file 3D first-person shooter packaged entirely in [FrostLine.html](FrostLine.html). Open the file directly in a modern browser and select **Deploy** to defend the relay station against three waves of enemy troops—no build step, local server, or network connection required.

## Quick Start

1. Open `FrostLine.html` in a modern desktop or mobile browser (double-click the file or drag it into a browser tab).
2. *(Optional)* Choose **Loadout** to pick a primary weapon, **Regular / Difficulty** in the bottom-left to change difficulty, or the **Settings** / **Controls** buttons.
3. Select **Deploy** (or press `Enter` on the title screen) to start.

> **Offline isolation:** `FrostLine.html` enforces a strict Content Security Policy (`default-src 'none'`, `connect-src 'none'`) and embeds all fonts, images, 3D geometry, shaders, textures, SVG icons, and Web Audio synthesis inside one file (~1.11 MB).

## Gameplay

Battle through **3 escalating waves** inside a `42 m × 46 m` enclosed alpine compound filled with shipping containers, cargo crates, equipment huts, and concrete barriers:

- **Waves (`groups`):**
  - **Wave 01:** 4 troops
  - **Wave 02:** 6 troops
  - **Wave 03:** 8 troops (firing 3-round bursts instead of 2-round bursts)
- **Resupply & Regeneration:** Between waves, health restores to `100`, your magazine refills, and grenades reset to `2`. Staying out of damage for your difficulty's recovery delay automatically regenerates health at `18 HP/s`.
- **Grenades:** Carry `2` frag grenades per wave (`1.52 s` fuse, bounce physics off cover/walls, `6.8 m` enemy blast radius occluded by cover, `3.6 m` self-damage radius).
- **Scoring:**
  - Elimination / Blast elimination: `+100` pts
  - Headshot (`3×` weapon damage): `+150` pts
  - Wave clear bonus: `+250` pts
- **Records:** Best completion times are tracked per difficulty in `localStorage`.

## Loadout

Select from three weapons in the **Loadout** menu before deploying:

| Weapon | Class | Magazine | Base Damage (Headshot) | Fire Interval | Reload | ADS Zoom | Base Spread | Recoil |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **VX-4** *(default)* | Assault rifle | 30 | 37 (111) | 0.101 s | 1.65 s | 1.60× | 0.008 | 0.79 |
| **Kestrel** | Submachine gun | 42 | 25 (75) | 0.069 s | 1.32 s | 1.38× | 0.014 | 0.60 |
| **Atlas** | Marksman rifle | 16 | 79 (237) | 0.265 s | 2.03 s | 2.40× | 0.002 | 1.24 |

Accuracy tightens when aiming down sights or crouching, and widens while moving.

## Difficulty Modes

| Difficulty | Enemy Damage | Enemy Fire Delay Multiplier | Enemy Movement Pace | Health Recovery Delay | Notes |
| --- | ---: | ---: | ---: | ---: | --- |
| **Scout** | 6 | 1.30× | 0.80× | 2.1 s | Additional 0.75× enemy hit-chance multiplier |
| **Regular** *(default)* | 9 | 1.00× | 1.00× | 3.0 s | Balanced firefights and steady recovery |
| **Elite** | 13 | 0.79× | 1.18× | 3.8 s | Aggressive squads and hard-hitting shots |

## Controls

### Desktop (Keyboard & Mouse)

| Action | Input |
| --- | --- |
| Move | `W` `A` `S` `D` |
| Look | `Mouse` (Pointer Lock, or mouse move + edge-turn fallback) / `Arrow keys` |
| Fire | `Left click` / `F` |
| Aim down sights (ADS) | Hold `Right click` / Toggle `Q` |
| Reload | `R` (auto-reloads when empty) |
| Throw grenade | `G` |
| Sprint | Hold `Shift` (moving forward) |
| Crouch | Hold `C` / `Left Ctrl` |
| Jump | `Space` |
| Mute / Unmute audio | `M` |
| Pause / Close dialog | `Esc` / `P` |

The game automatically pauses if Pointer Lock is exited, the window loses focus, or the browser tab is hidden.

### Touch / Mobile

Touch controls activate automatically on coarse-pointer or touch input:

- **Left thumbstick:** Move (push to outer edge >93% to sprint)
- **Right screen drag:** Look
- **Fire button:** Hold/drag to shoot and aim simultaneously
- **Crosshair button:** Toggle ADS
- **Reload / Grenade / Pause buttons:** Dedicated on-screen controls

## Settings & Local Persistence

Accessible from the main menu gear icon or the pause menu:

- **Look sensitivity:** `25%` – `200%` (default `100%`)
- **Mute audio:** Toggle synthesized sound and wind
- **Aim assist:** Subtle target steering when firing with touch, `F`, or arrow keys
- **Camera motion & snow:** Toggles head-bob, weapon breathing/sway, full recoil kick, and falling snow particles (defaults off if OS/browser `prefers-reduced-motion: reduce` is enabled)
- **Invert vertical look:** Reverses pitch input

All preferences and per-difficulty best times are stored locally under the `localStorage` key `northwatch-offline-v1`.

## Technical Architecture

- **Dual 3D Renderer (`initRenderer`, `softMesh`, `raster`):**
  - **Primary (WebGL 1):** Packed 32-byte interleaved vertex buffers (`pos`, `tint`, `uv`) with vertex-shader distance fog (`smoothstep`) and dynamic resolution scaling capped to a `2,048,000` pixel budget (`max 2048` px dimension).
  - **Fallback (Software 2D Canvas):** Pure JavaScript perspective-correct (`1/z`) triangle rasterizer with near-plane clipping (`NEAR = 0.035`), backface culling, and a `Float32Array` depth buffer if WebGL initialization fails.
  - **Two-Pass Viewmodel:** Renders the world first, clears only the depth buffer, and renders the first-person weapon with a separate focal length so rifles never clip into cover.
- **Procedural Assets & Pre-Baked Shadows (`Geometry`, `bakeMaterials`, `buildScenery`, `buildGear`):**
  - Builds the arena, perimeter walls, guard towers, radar dishes, enemy soldiers, grenades, and first-person weapons from `box`, `tube`, and `rod` primitives with directional + ambient vertex shading (`lightOn`).
  - Paints a single `2048×2048` procedural `<canvas>` texture atlas at startup (corrugated steel, hazard stripes, signage, tire tracks, and pre-baked contact/cast ground shadows) plus a `2048×1024` gradient sky blended with an embedded mountain horizon image (`#peaks`).
- **2D HUD Overlay (`missionHUD`, `radar`, `reticle`, `effects`):**
  - Overlaid `<canvas id="hud">` renders the rotating minimap radar, wave progress bar, score/timer, dynamic reticle with projected reflex-sight dot, hitmarkers, directional damage arcs, low-HP vignette, enemy health bars/chevrons, muzzle flashes, tracers, sparks, and snow.
- **Simulation & AI (`loop`, `tick`, `routes`, `towardPlayer`, `hitBox`):**
  - Fixed-timestep sub-stepping (`<= 1/90 s`, frame `dt` clamped to `<= 0.09 s`).
  - Shared `41 × 45` reverse-BFS distance field (`distMap`) updated every `0.34 s` for enemy pathfinding, paired with neighbor separation and unified ray-AABB `hitBox` checks for bullets (separate head and body hitboxes), AI sight lines, and grenade blast occlusion.
- **Synthesized Web Audio (`listen`, `shotSound`, `cue`):**
  - Generates a reusable 2-second white-noise `AudioBuffer` on first user gesture and shapes gunshots (with distance attenuation for enemies), reloads, footsteps, explosions, hit/kill chimes, UI clicks, and ambient alpine wind using `BiquadFilterNode` and `OscillatorNode`.

## Editing & Customization

`FrostLine.html` includes an inline script structured around easy-to-edit sections:

- `mapPlan()` — Obstacle layout (`container`, `case`, `hut`, `barrier`) within `fieldX` × `fieldZ`
- `buildScenery()` — Arena floor, perimeter wall, surrounding buildings, radio towers, and radar dishes
- `guns` — Weapon stats (`cap`, `interval`, `power`, `reload`, `zoom`, `spread`, `recoil`, `tone`, `range`)
- `difficulties` — Difficulty presets (`damage`, `rate`, `pace`, `recover`)
- `groups` — Enemy spawn positions for Waves 1–3
- `tick()` / `paint()` — Simulation loop and rendering entry points
- `begin()` / `finish()` — Match startup, pause transitions, and end-of-mission summary

## Font Attribution

`FrostLine.html` embeds subsets of **Oswald** (Copyright 2016 The Oswald Project Authors) and **Barlow** (Copyright 2017 The Barlow Project Authors), both licensed under the **SIL Open Font License, Version 1.1** (full license text is included at the bottom of `FrostLine.html`).
