# Interactive Portfolio Website

🔗 **Live demo:** https://munna-at-work.github.io/portfolio-website

A personal portfolio built from scratch with plain **HTML, CSS and JavaScript**: no frameworks or libraries, all in one file.

## Features
- **Circuit-board layout:** a central chip branches like a tree into Skills, Interests, Collaboration and Projects
- **3D wireframe terrain** that bulges up under the cursor
- **Green smoke and mountain ridges** that rise where the cursor moves
- **Twinkling stars** that glow as the cursor nears and sparkle when touched
- **Eye cursor:** the pupil follows mouse direction, opens over links and blinks on empty clicks
- **Live circuit lines:** current flows through a trace when the cursor touches it
- **Spaceship** with an engine-fire particle trail, launching corner to corner every 5 s
- **Multi-cursor typing intro:** 8 labelled cursors type the page letter by letter at human pace
- **Beat-synced intro:** the name, icons and cards appear on the beats of the soundtrack
- **Audio-reactive UI:** icons, skill chips, headings and the terrain pulse with the music's loudness
- Responsive on desktop and mobile, and respects reduced-motion settings

## How it works
| Part | Technique |
|---|---|
| Terrain, stars, smoke, mountains, spaceship | Canvas 2D, `requestAnimationFrame` |
| Chip and circuit traces | SVG drawn at real pixel size with `ResizeObserver` |
| Beat sync | Beats and loudness envelope pre-computed from the track (spectral flux and RMS in Python), then matched to `audio.currentTime` |
| Pulse effects | One CSS custom property (`--lv`) updated every frame |
| Typing intro | Each text node split into letters, then shared across 8 cursors with load balancing |

## Run locally
Download `index.html` and open it in a browser. That's it.

## Author
**Munna Kumar**: B.Tech CSE, Bennett University
[GitHub](https://github.com/munna-at-work) · [LinkedIn](https://www.linkedin.com/in/munna-kumar-32186b433/) · munnakr1899@gmail.com
