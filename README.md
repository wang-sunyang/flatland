# FLATLAND · 降维

> **You are present, and the world appears. You leave, and the world fades away. You are not its god — you are one with it.**

[![Play in browser](https://img.shields.io/badge/▶%20PLAY%20NOW-wang--sunyang.github.io%2Fflatland-6c5ce7?style=for-the-badge)](https://wang-sunyang.github.io/flatland/)

**Play it here:** <https://wang-sunyang.github.io/flatland/>

A single-file, browser-based multidimensional experience. No build step, no assets, no server required — just open `index.html`. *[中文文档](README.zh-CN.md)*

---

## What it is

FLATLAND is an interactive sketch about **presence, dimensions, and impermanence**. You walk through six chapters, each rendered in a different number of dimensions. The world does not exist "out there" — it reveals itself around you, and quietly forgets itself when you are gone.

| Chapter | Mode | Idea |
|---|---|---|
| I · The Plane | `2d` | A flat world of markers and blanks. What you don't see is still there. |
| II · The Fissure | `iso2.5d` | Isometric depth. A fold sweeps the world and presses pillars flat. |
| III · The Depth | `3d` | Three.js. An axis into the fog, a distant structure, a light that breathes. |
| IV · The Slice | `slice4d` | W-axis slicing. "Seeing every possibility" becomes a visible color. |
| V · The Echo | `echo` | Your past selves leave a trail. Stop, and the past catches up. |
| Finale · Dimension Reduction | — | The theme, spoken in four lines. The world fades to near-black. |

The experience is deliberately quiet: no enemies, no score, no fail state. It is a place to walk through, not a puzzle to win.

## Play

Open the [live page](https://wang-sunyang.github.io/flatland/) — or download `index.html` and double-click it. Everything is inline except Three.js (loaded from a CDN for Chapter III; the chapter gracefully degrades without WebGL).

A boot screen greets you; press **Enter** to begin. To jump straight into a chapter, use URL hashes:

```
#mode=2d        # Chapter I
#mode=iso2.5d   # Chapter II
#mode=3d        # Chapter III
#mode=slice4d   # Chapter IV
#mode=echo      # Chapter V
&skip           # skip boot screen and intro
```

Example: `https://wang-sunyang.github.io/flatland/#mode=echo&skip`

## Controls

| Action | Keyboard | Touch | Gamepad |
|---|---|---|---|
| Move | Arrow keys / A D | Left virtual joystick | Left stick |
| Jump | Space / J | Jump button | A |
| Switch W slice | Q / E | W− / W＋ | LB / RB |
| Slow motion | L | Slow button | B |
| Switch chapter | 1 – 5 | Top chapter bar | Select |
| Settings | Esc / P | Settings button | Start |

Each chapter ends with a short "insight" seal; a few seconds later the world fades and **advances automatically** to the next chapter (you can skip ahead any time with 1–5). Completing all six chapters triggers the *Finale* — a mirror of the opening: the coordinate universe folds itself back down to a single point of light, then fades into negative space.

A debug panel (toggleable in Settings) exposes all director effects and chapter reset.

## Under the hood

Everything lives in a single `index.html` with three stacked canvases (`#stage`, `#stage3d`, `#overlay`) and an `AXIS` namespace:

- **`IDimensionMode`** — all five chapters implement `enter / exit / update / render / worldToScreen`, sharing one logical coordinate system `(x, y, z)`.
- **`Director`** — a timeline-based presentation system with a registry of composable effects (flash, shake, zoom, particles, impact waves, subtitles, chime, rumble…).
- **`Audio`** — fully procedural Web Audio: a continuous ambient drone whose root note shifts with each dimension, plus non-integer harmonic chimes.
- **`Presence`** — real-world time callback: come back after a long absence and the world remarks on it.
- **`Atmosphere` / `Progress` / `Boot` / `Settings` / `Gamepad` / `TouchControls` / `Store` / `UI`** — mood, six-chapter progression, startup, preferences, and input sources.

Input is merged from keyboard, touch and gamepad into a single clamped vector, so any device can play. No framework, no bundler, no external fonts or images.

## Repository contents

| File | Description |
|---|---|
| `index.html` | The entire playable prototype |
| `README.zh-CN.md` | Chinese README |
| `降维-核心设计文档.md` | Theme, emotional guidelines, Chinese aesthetics *(Chinese)* |
| `降维-设定大纲与剧本.md` | Worldbuilding and script *(Chinese)* |
| `降维-技术方案与架构.md` | Technical design and phase log *(Chinese)* |
| `降维-代码审查报告.md` | Code review with 22 findings and fix log *(Chinese)* |

## Design notes

The project deliberately embraces "doing less": one motif — *you are the world's companion, not its master* — expressed through dimension shifts rather than text. Its visual language borrows from Chinese aesthetics: **留白 (negative space)**, **虚实 (void and solid)**, **顿悟 (sudden insight)**, and **大音希声 (the greatest sound is faint)**.

Built as an ongoing sketch. Feedback and ideas are welcome.
