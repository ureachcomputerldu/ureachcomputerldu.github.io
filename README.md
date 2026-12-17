# ureachcomputerldu.github.io

Personal landing page hosted on GitHub Pages.

**Live at:** https://ureachcomputerldu.github.io

## Features

- Live clock set to **Asia/Kuching (GMT+8)** — updates every second
- Dynamic **weather for Lahad Datu, Sabah** via [Open-Meteo](https://open-meteo.com/) (free, no API key) — temp, feels-like, conditions, humidity, wind; refreshes every 10 min
- **Aurora-glitter particle background** — canvas engine with mouse-repel and click bursts, DPR-capped, pauses when tab hidden, respects `prefers-reduced-motion`
- Hyperlinked username → GitHub profile
- Link buttons: WhatsApp, Gmail, and a live **Google search** widget
- **Widget dock** — tab bar at the bottom of the card opens one widget panel beside it (desktop): calculator, timer/stopwatch/pomodoro, speed test, multi-city air quality, MY holidays, MYR currency converter
- Single-file site (`index.html`), no build step, no dependencies

## Structure

```
index.html    - the entire site (markup, styles, scripts)
avatar.png    - profile picture (256x256)
favicon.png   - browser tab icon
images.jfif   - original avatar source
```

## Deploy

Pushes to `main` deploy automatically via GitHub Pages.

```bash
git add . && git commit -m "update" && git push
```
