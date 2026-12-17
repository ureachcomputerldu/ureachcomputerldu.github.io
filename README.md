# ureachcomputerldu.github.io

Personal landing page hosted on GitHub Pages — built for shared office computers: fast, zero-config, no sign-in.

**Live at:** https://ureachcomputerldu.github.io

## Features

- Live clock set to **Asia/Kuching (GMT+8)** — updates every second
- Dynamic **weather for Lahad Datu, Sabah** via [Open-Meteo](https://open-meteo.com/) (free, no API key) — temp, feels-like, conditions, humidity, wind, **UV index**; refreshes every 10 min
- **Google search bar** — autofocused on desktop so typing goes straight to search
- **Aurora-glitter particle background** — canvas engine with mouse-repel and click bursts, DPR-capped, pauses when tab hidden, respects `prefers-reduced-motion`
- Hyperlinked username → GitHub profile
- Link buttons: WhatsApp, Gmail

## Widget dock

Tab bar at the bottom of the hero card opens one widget panel beside it (desktop; stacks on mobile). All widgets lazy-load on first open.

| Tab | Widget | Source |
|---|---|---|
| 🧮 Calc | Calculator | Pure JS — tokenizer/parser, no `eval` |
| ⏱️ Timer | Timer / stopwatch / pomodoro | Pure JS |
| 🚀 Speed | Speed test | Cloudflare speed API (user-initiated) |
| 😷 Air | Air quality — 10 Malaysian cities, PM2.5/PM10 detail | Open-Meteo air-quality API, 10-min cache |
| 📅 Cal | Month calendar with Malaysian public holidays | [MyCal API](https://github.com/Junhui20/malaysia-calendar-api) (Sabah scope), custom zero-dep renderer |
| 💱 FX | MYR → USD/EUR/GBP/CNY/JPY/KRW/CHF/AUD/CAD/IDR | open.er-api.com |
| 📰 News | Top stories — switchable sources: Hacker News, Dev.to, Wikipedia "On this day" | Algolia HN API · dev.to API · Wikimedia REST |
| 📐 Units | Unit converter — length, weight, volume, speed, data, temperature | Pure JS |
| 📝 Note | Quick notepad — **session-only** (no storage; safe on shared computers) | Pure JS |

## Design notes

- Single-file site (`index.html`), no build step, no dependencies, no API keys
- All API-derived strings HTML-escaped; external links get `noopener`; news URLs restricted to `https?`
- Graceful degradation: every widget shows an inline error + ↻ Retry on failure
- Keyboard: `Esc` closes the widget panel; dock tabs are ARIA tablist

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
