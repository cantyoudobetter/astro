# Astro

A faithful single-file recreation of the classic **1979 Atari Asteroids** arcade game.

Just open `astro.html` in any modern browser — no build step, no dependencies, works completely offline.

## Play

- **Desktop**: Open the file directly or serve it locally.
- **Mobile**: Full touch support with on-screen controls (works great on phones and tablets).

## Features

- Authentic vector-style graphics and physics (as close as possible to the original arcade)
- All the classic mechanics: thrust, hyperspace, big + small UFOs, progressive difficulty
- High-quality sound via Web Audio API (lasers, explosions, heartbeat, UFO drone)
- Local high-score persistence (saved in your browser)
- Responsive design: keyboard controls on desktop + large, easy-to-use touch zones on mobile
- Single self-contained HTML file (~40 KB)

## Controls

### Desktop (Keyboard)

| Key          | Action      |
|--------------|-------------|
| ← / → or A / D | Rotate     |
| ↑ or W       | Thrust     |
| Space        | Fire       |
| H            | Hyperspace |
| P            | Pause      |

### Mobile (Touch)

- **Left edge** — Rotate left
- **Right edge** — Rotate right
- **Bottom center strip** — Thrust
- **Red circle (bottom-right)** — Fire
- **"HYPER" pill (top-right)** — Hyperspace
- **Top center "PAUSE"** — Pause

Tap anywhere on the title or game-over screens to start / restart.

## How to run locally

```bash
# Easiest
open astro.html

# With a local server (recommended when testing on mobile on the same network)
npx serve .
# or
python3 -m http.server 8000
```

Then open `http://localhost:8000/astro.html` in your browser (or the IP address of your machine from your phone).

## GitHub Pages (instant live demo)

1. Go to the repo on GitHub
2. Settings → Pages
3. Source: "Deploy from a branch" → Branch: `main` / Root
4. Save

Your game will be live at:  
`https://cantyoudobetter.github.io/astro/`

## Tech notes

- Pure vanilla JavaScript + HTML5 Canvas + Web Audio API
- No frameworks, no external files, no build process
- Designed to feel and play as close as possible to the 1979 original hardware

## Credits

1979 Atari Inc. — this is a non-commercial homage and faithful recreation.

---

Enjoy the asteroids! 🚀
