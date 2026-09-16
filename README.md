# GTA VI — Neon Bay

A top-down open-world driving/shooting game written from scratch in **one HTML file**.
No engine, no framework, no images, no audio files, no build step — just `index.html`,
the raw 2D canvas API and the Web Audio API.

> Unofficial fan tribute. Not affiliated with, endorsed by, or connected to
> Rockstar Games or Take-Two Interactive.

## Play

Open `index.html` in any modern browser. That's it.

## Controls

Desktop:

| Key | Action |
| --- | --- |
| `W A S D` / arrows | drive / walk |
| Mouse | aim |
| Left click | shoot |
| `F` | enter / exit vehicle |
| `Space` | handbrake |
| `Shift` | sprint |
| `E` | start a job at a `!` marker |
| `1` `2` `3` `4` | pistol / uzi / shotgun / RPG |
| `Tab` | city map |
| `H` | horn &nbsp;·&nbsp; `R` radio &nbsp;·&nbsp; `M` mute |
| `P` / `Esc` | pause |

Touch (controls appear on first tap):
drag anywhere on the left half to steer or walk · **FIRE** shoots with auto-aim ·
**F** enters/exits a car · **HB** is the handbrake · map and pause sit top-right.

## What's in it

- **Procedural city** — a seeded generator lays out a 13×13 block island: downtown
  towers, mid-rise, suburbs, parks, parking lots and a beachfront strip, with
  recursive lot subdivision so no two blocks repeat. Buildings are extruded in
  pseudo-3D from the camera, with lit windows, neon trim, helipads, rooftop pools
  and water tanks.
- **Arcade vehicle physics** — per-axis forward/lateral velocity, speed-dependent
  steering authority, grip-based drift, handbrake slides, skid decals, impulse-based
  car-to-car collisions and corner-accurate building collisions. Seven vehicle
  classes from bikes to trucks.
- **Traffic AI** — cars navigate the real road graph with right-hand lane offsets,
  look-ahead braking, junction turn weighting and stuck recovery.
- **Pedestrians** — wandering civilians that panic at gunfire, gangsters and police
  that hunt and shoot back.
- **Wanted system** — five stars driven by a heat meter, escalating police response,
  drive-by-capable patrol cars, foot cops, *Busted* and *Wasted* states, and
  Pay'n'Spray garages that launder your heat for $200.
- **Missions** — four randomly generated job types (courier runs, car repos, hits and
  rampages) with timers, payouts and off-screen objective arrows.
- **Day/night cycle** — a real lighting pass: darkness is punched out by street lamps,
  headlights, muzzle flashes and explosions on a separate light buffer, plus a
  sunset colour grade.
- **Synthesised audio** — every sound is generated at runtime: engine note tracking
  wheel speed, sirens, gunshots, explosions, horns, and a small synthwave sequencer
  for the car radio.
- **HUD** — health/armour/stamina, cash, wanted stars, live minimap, full city map,
  speedometer and vehicle condition, laid out on one scale factor so it stays
  readable from a 390px phone to a widescreen monitor.
- **Touch support** — a floating thumbstick and action buttons appear on first
  touch, with auto-aim standing in for the mouse.

## Layout

Everything lives in `index.html`, in numbered sections:

```
1  math helpers            10 vehicle physics        19 ground rendering
2  world constants         11 pedestrians            20 entity rendering
3  city generation         12 bullets                21 buildings + props
4  canvas + camera         13 wanted level           22 lighting
5  audio synthesis         14 enter / exit vehicle   23 minimap prerender
6  input                   15 markers + missions     24 HUD
7  game state              16 world streaming        25 frame composition
8  collision               17 player + main update   26 UI plumbing
9  damage + death          18 drawing helpers        27 boot
```
