# My 3D World 🌍

A browser-based 3D interactive world built with [Three.js](https://threejs.org/).

## Features

- **Open terrain** — rolling hills, height-mapped ground with a deep lake basin
- **Gold cart** — drive across the terrain (press `E` to enter/exit)
- **Collectible coins** — 35 glowing coins scattered across the world
- **Slippery zones** — wet pavement patches that send you sliding with ice-like physics
- **Lake** — walk in and drown (respawn at origin after 3 seconds)
- **Ruined staircase** — 5-step ancient stone stairs you can climb or be blocked by
- **3 Escalators** — full-size moving escalators that carry you to the top and launch you off
- **Warning signs** — wooden boards near hazards ("SLIPPERY", "NO SWIMMING")
- **55 trees** with collision — walk around them, not through them
- **Animated robot character** — Walk, Run, Dance, Jump with smooth transitions and bounce

## Controls

| Input | Action |
|---|---|
| `↑ ↓ ← →` | Move character |
| `Mouse drag` | Orbit camera |
| `Scroll` | Zoom in/out |
| `E` | Enter / exit gold cart |
| **Walk / Run / Dance / Jump buttons** | Set movement mode |

## Running Locally

Requires a local HTTP server (browser blocks ES module imports from `file://`):

```bash
cd "My3DWorld"
python3 -m http.server 8080
```

Then open [http://localhost:8080](http://localhost:8080) in Chrome.

## Tech Stack

- [Three.js r160](https://threejs.org/) — 3D rendering
- [RobotExpressive.glb](https://threejs.org/examples/#webgl_animation_keyframes) — character model with skeletal animations
- [lobe.hdr](https://threejs.org/examples/) — HDR environment lighting
- Pure vanilla JS, single `index.html` file — no build step

## World Map

```
        [Hill]          [Escalator 2]
   [Trees]   [Stairs]
        [Start]   [Cart]
  [Lake]    [Slippery]
        [Escalator 1]      [Escalator 3]
```
