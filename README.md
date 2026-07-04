# VOXEL//ROBOTS GLM5.2

The enhanced sequel to [voxel-robots-2](https://github.com/arecibo-sys/voxel-robots-2) — a sector-shifting voxel arena shooter in a single HTML file, now with **six shifting sectors, six procedural soundtracks, seven enemy types, four unique boss patterns, thirteen upgrade modules, seven pickup types, bombs, shields, heat management, minimap, and three game modes**.

**Play:** https://arecibo-sys.github.io/voxel-robots-glm5.2/

## What's new in GLM5.2

### Six sectors, six soundtracks
Every 3 waves the arena shifts to a new world — palette, architecture, fog, and music all change live:

| Sector | Look | Soundtrack |
|---|---|---|
| **DUST** | classic beige / ink | Acid techno — 142 BPM, TB-303 resonant bassline |
| **MONOLITH** | black world, beige robots, 2001-style slabs | Deep techno — 124 BPM, sub bass + dark pads |
| **FROST** | cold white / ink | Minimal synth — 112 BPM, blip melody + echo |
| **FURNACE** | dark warm, industrial pillars | Industrial — 138 BPM, distorted kicks + metallic hits |
| **NEON** ✨ | dark purple, glowing strips | Synthwave — 128 BPM, sawtooth bass + dreamy lead |
| **VOID** ✨ | pure black / white | Breakcore — 160 BPM, fractured breakbeats + square riffs |

All music is generated live in the Web Audio API — zero audio files.

### Calm Protocol
Press `C` to swap any soundtrack for a slow ambient drone — evolving pad chords and soft bells for focused play.

### Seven enemy types (was 5)
- **Scout** — standard melee
- **Brute** — slow, heavy hitter
- **Spitter** — ranged, keeps distance
- **Swarmling** — fast, comes in packs
- **Charger** ✨ — telegraphs charge, then sprints
- **Shielded** ✨ — front-facing shield, takes reduced damage
- **BOSS** — 4 unique boss patterns (radial burst, spiral+teleport, laser sweep+ring, minion spawner)

### Thirteen upgrade modules (was 9)
Overclock, Hollow Point, Servo Legs, Twin Cannon, Pierce Round, Dash Cell+, Plated Hull, Magnet Core, Nano Repair, **Ricochet** ✨, **Lifesteal** ✨, **Barrage** ✨, **Shield Cell** ✨

### Seven pickup types (was 4)
Energy Core, Mango//Chili, Max Cola, Lemon Cell, **Shield Cell** ✨, **Bomb Charge** ✨, **Time Warp** ✨

### New systems
- **Bombs** — press `SPACE` to detonate, damages all enemies in radius, destroys enemy bullets
- **Shield** — absorbs damage before hull, regenerates with Shield Cell upgrade
- **Heat meter** — firing builds heat, overheat forces cooldown
- **Minimap** — real-time tactical view (desktop only)
- **Floating damage numbers** — see your DPS
- **Dash trails** — particle trail on phase dash
- **Wave progress bar** — top of screen
- **Three game modes** — Classic, Endless, Daily
- **Ricochet bolts** — bounce between enemies
- **Lifesteal** — heal on kill
- **Barrage** — extra shots per volley
- **Time Warp** — slows enemies to 50% speed for 6 seconds

## Controls

**Desktop:** `WASD` move · mouse aim · click fire · `Shift` dash · `Space` bomb · `C` calm · `M` mute · `P` pause

**iPhone / iPad:** left side virtual joystick · right side aim + autofire · on-screen DASH / BOMB / pause buttons. Safe-area aware, tuned pixel ratio and shadows for mobile GPUs.

## Tech

- [Three.js](https://threejs.org) r160 (ES module via CDN import map)
- Web Audio API — lookahead scheduler, 6 style engines + ambient, all synthesis from oscillators & noise
- Zero assets, zero build step, one file

## Design

Beige + black aesthetic maintained across all sectors. The only color is the boss eye (red) and shield/Time Warp accents (blue). Modern, intuitive HUD with panel-style UI elements and drop shadows.