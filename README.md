# Snake Game — HTML/CSS/JavaScript

A classic **Snake** game built with **vanilla JavaScript**, **HTML**, and **CSS**.  
Features smooth grid movement, score & high‑score tracking, sound effects, and **increasing difficulty** as you play.

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-2ea44f)](https://meetadalaja.github.io/Snake-Game/)
[![Last commit](https://img.shields.io/github/last-commit/MeetAdalaja/Snake-Game)](https://github.com/MeetAdalaja/Snake-Game/commits/main)
[![Repo size](https://img.shields.io/github/repo-size/MeetAdalaja/Snake-Game)](https://github.com/MeetAdalaja/Snake-Game)
![Tech](https://img.shields.io/badge/HTML-CSS-JS-informational)

---

## 🎮 Play Now

**▶️ https://meetadalaja.github.io/Snake-Game/**

If the page shows only score text at first, press any **arrow key** to start and the board will appear.

---

## ✨ Features

- ✅ Pure **HTML/CSS/JS** (no frameworks)
- 🚀 **Progressive difficulty** (speed ramps up as you score)
- 🔊 **Sound FX** for food, move, play, and game over (`/food.wav`, `/move.mp3`, `/play.wav`, `/gameover.mp3`)
- 🧾 **Score + High Score** UI
- 🖼️ Themed background (`/bg.png`)
- ⌨️ **Keyboard controls:** Arrow keys (↑ ↓ ← →)

> Tip: If you prefer **WASD**, you can easily add extra key bindings in the JS input handler.

---

## 🗂️ Project Structure

```text
Snake-Game/
├─ css/           # Styles
├─ js/            # Game logic (snake, food, input, render, loop)
├─ bg.png         # Background image
├─ index.html     # Entry point
├─ food.wav       # Audio: eat food
├─ move.mp3       # Audio: movement
├─ play.wav       # Audio: start
└─ gameover.mp3   # Audio: game over
```

---

## ⚙️ Run Locally

**Option A — Open directly (works for most browsers):**
```text
double‑click index.html
```

**Option B — with a tiny server (recommended for consistent audio/CORS):**
```bash
# Python 3
python -m http.server 8000
# then open http://localhost:8000 in your browser
```

---

## 🧩 Customize

Common tweaks live in the JS files under `js/`:

- **Grid/Cell size** – change the drawing scale
- **Initial speed** – adjust base snake speed
- **Difficulty curve** – change how speed scales with score
- **Colors & theme** – update CSS in `css/` or canvas draw styles in JS
- **Controls** – add WASD or mobile buttons

> Commit your changes and push; GitHub Pages will serve from the `main` branch automatically if configured.

---

## ✅ To‑Do Ideas

- [ ] Add **pause (P)** and **restart (R)** keys
- [ ] Add **obstacles** or walls toggle
- [ ] Mobile touch controls (on‑screen D‑pad)
- [ ] High‑score persistence with `localStorage`

---

## 🐞 Troubleshooting

- **No sound?** Some browsers block autoplay; interact once (keypress/click) to enable audio.
- **Blank page?** Open DevTools → Console and check for 404s on assets; ensure all files reside at repo root/expected paths.

---

## 📜 License

If you plan to open‑source this, add a `LICENSE` file (e.g., MIT). Until then, all rights reserved to the author.

---

## 🙏 Credits

Built by **Meet Adalaja**.  
Audio and image assets included in this repository are for demo/game use within this project.
