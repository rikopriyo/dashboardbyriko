# RIKO PRIYO // DASHBOARD

> Neobrutalist creative dashboard — live digital clock, interactive task calendar, pomodoro focus studio, project tracker, and world clocks. Built as a single-file, offline-friendly web app.

[![Accessibility](https://img.shields.io/badge/Lighthouse-Accessibility%20100-brightgreen)](#)
[![Best Practices](https://img.shields.io/badge/Lighthouse-Best%20Practices%20100-brightgreen)](#)
[![SEO](https://img.shields.io/badge/Lighthouse-SEO%20100-brightgreen)](#)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## ✨ Features

- **Live chronos** — real-time clock with 12/24H toggle, milliseconds, ISO/Unix/epoch quick copy, day-of-year & week number.
- **Synced calendar** — click any date to view/add tasks; tasks appear as colored dots on the monthly grid; jump-to-date from project cards.
- **Creative dashboard** — filterable project/task board (DKV / School / Event), KPI counters, annual & daily progress bars, toolkit skill mastery.
- **Softmodification Studio** — 25/5/15 minute modes (pomodoro), session counter, creative scratchpad with auto-save.
- **Weather, Sun & Prayer** — current weather, 24h temperature chart, hourly & 7-day forecast, sunrise/sunset sun-arc, rain-radar map, and today's prayer times (Kemenag).
- **World clocks** — Surabaya (WIB), Tokyo, London, New York.
- **Theme** — light/dark, follows system by default, persisted in `localStorage`, address-bar color syncs.
- **Motion system** — 18 micro-interactions: hero rise-in, scroll reveal with stagger, 3D tilt, hover lift, image zoom, card press, skill tiles, brutal buttons, polaroid, OS folders, nav underline, marquee, modal pop, circular theme reveal, custom cursor, back-to-top, skip link, zoom hint.
- **Accessibility** — `aria-current`, `aria-expanded`, `aria-live`, `aria-pressed`, keyboard navigation (Esc/←/→/Tab), lime focus ring, skip link.
- **SEO** — JSON-LD `Person`, Open Graph + Twitter card, canonical, SVG favicon.
- **Performance** — hero image preload, CDN preconnect, lazy-loaded lower images, explicit dimensions (CLS 0).

## 🛠 Tech Stack

- HTML5 + [Tailwind CSS](https://tailwindcss.com/) (CDN) + vanilla JavaScript
- [Space Grotesk](https://fonts.google.com/specimen/Space+Grotesk) & [Space Mono](https://fonts.google.com/specimen/Space+Mono)
- No build step, no dependencies to install — runs entirely in the browser

## 🚀 Run Locally

Just open `index.html` in any modern browser.

Or serve it with a static server (recommended so asset paths resolve):

```bash
# Python 3
python -m http.server 8123

# Node
npx serve .

# PowerShell (Windows, no Python/Node needed)
powershell -File serve.ps1
```

Then visit `http://localhost:8123/`.

## 📁 Structure

```
dashboard/
├── index.html              # The whole app (HTML + CSS + JS)
├── assets/
│   ├── ceasar-riko.jpg     # Profile photo
│   ├── project-dkv.svg     # Project thumbnail
│   ├── project-school.svg
│   └── project-event.svg
├── serve.ps1               # Optional PowerShell static server
├── README.md
├── LICENSE
└── .gitignore
```

## 🎨 Customization

- **Colors / tokens** — edit the CSS custom properties in `:root` and `html.dark` (`--neo-lime`, `--neo-pink`, `--bg-main`, …).
- **Seeded tasks** — edit the seed array in the script section of `index.html`.
- **Profile photo** — replace `assets/ceasar-riko.jpg` (keep the same filename or update the `src`).
- **Domain / SEO** — update `https://rikopriyo.dev/` occurrences in `<head>`.

## 📊 Lighthouse (settled, after animations finish)

| Category        | Score |
|-----------------|-------|
| Accessibility   | 100   |
| Best Practices  | 100   |
| SEO             | 100   |

## 📤 Upload checklist (GitHub)

**Upload (commit & push):**
- `index.html`
- `assets/` (ceasar-riko.jpg, project-*.svg)
- `README.md`, `LICENSE`, `CONTRIBUTING.md`, `.gitignore`, `.nojekyll`
- `serve.ps1` (opsional, untuk server lokal Windows)

**Jangan upload (diabaikan otomatis oleh `.gitignore`):**
- `.DS_Store`, `Thumbs.db`, `desktop.ini`
- `.vscode/`, `.idea/`
- `*.log`, `*.tmp`

**Jangan upload (file pribadi / sementara):**
- Foto asli beresolusi tinggi di luar `assets/`
- Draft/backup (`*.bak`, copy manual)
- Kredensial / token / file `.env`

> Tip: cek dengan `git status` sebelum commit. Jika ada file yang tidak diinginkan, tambahkan namanya ke `.gitignore`.

[MIT](LICENSE) © Riko Priyo (Ceasar Riko).

## 👤 Author

**Riko Priyo** — DKV student & creative designer, Surabaya, Indonesia.
Open for collaboration: design, UI/UX, motion, illustration.
