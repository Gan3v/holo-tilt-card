# 🃏 Holo Tilt Card

A 3D mouse-tracked tilt card with dynamic glare and a holographic sheen — hand-coded in a **single HTML file**. No frameworks, no libraries, no bloat.

## ✨ Features

- **3D perspective tilt** that follows your cursor (`rotateX` / `rotateY` + `perspective`)
- **Dynamic glare** — a radial highlight that tracks the mouse via CSS custom properties
- **Holographic sheen** — a hue-shifting gradient using `color-mix()` and `mix-blend-mode: screen`
- **Real depth** — content layers float at different heights with `translateZ` and `transform-style: preserve-3d`
- **Respects `prefers-reduced-motion`** — animations switch off for users who ask for it
- Fully responsive, ~200 lines total

## 🚀 Run it

No build step. Just open the file:

```
open index.html
```

Or drop it on GitHub Pages for a live demo.

## 🧠 How it works

The JavaScript is only ~25 lines: it normalizes the cursor position inside the card to a `-0.5 … 0.5` range, converts that into tilt angles, and pushes the values into CSS custom properties (`--mx`, `--my`, `--rx`). All the visual work — glare, sheen, depth — happens in pure CSS.

```js
const nx = (e.clientX - r.left) / r.width - 0.5;
const ry = (nx * MAX_TILT).toFixed(2);
card.style.transform = `rotateX(${rx}deg) rotateY(${ry}deg) scale(1.03)`;
```

## 📄 License

MIT — use it, remix it, ship it.
