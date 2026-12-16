# ureachcomputerldu.github.io

Personal landing page hosted on GitHub Pages.

**Live at:** https://ureachcomputerldu.github.io

## Features

- Live clock set to **Asia/Kuching (GMT+8)** - updates every second
- Dynamic **weather for Lahad Datu, Sabah** via [Open-Meteo](https://open-meteo.com/) (free, no API key) - temperature, feels-like, conditions, humidity, wind; refreshes every 10 minutes
- Direct button to the GitHub profile
- Single-file site (`index.html`), no build step, no dependencies

## Structure

```
index.html   - the entire site (markup, styles, scripts)
avatar.png   - profile picture (256x256)
```

## Deploy

Pushes to `main` deploy automatically via GitHub Pages.

```bash
git add . && git commit -m "update" && git push
```
