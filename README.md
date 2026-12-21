# Donostiko hondartzak 🌊

Live beach webcams from Donostia and the Gipuzkoa coast, in one pocket-sized page.
Zoom, rewind, record, time-lapse, tides and waves. One HTML file, no install, no nonsense (yep… vibe-coded).

**Open it:** https://mdjmdj.github.io/hondartzak/

---

## What it does

- **Three live cameras, stacked.** Ondarreta, La Concha and Zurriola by default. Swap any slot for another beach on the Gipuzkoa coast (Hondarribia to Saturraran).
- **Zoom per camera.** Pinch or double-tap; pan with one finger.
- **Rewind up to 30 s.** Missed the wave? Jump back, scrub, pause.
- **Screenshot and record.** Saved straight to your Downloads, exactly what you see, zoom included.
- **Time-lapse.** One photo every 5 s to 5 min, exported as MP4 or as a ZIP of the original photos.
- **Sea and weather.** Waves, water temperature, tides, wind, sunrise and sunset, 7-day forecast.
- **Data counter.** See how much mobile data the cameras use (about 2 Mbit/s each).
- **Keeps the screen on** while you watch, if you want.

## How to use

| Gesture | Action |
| --- | --- |
| Tap a camera | Hide or show its controls |
| Double-tap / pinch | Zoom in and out |
| Drag (when zoomed) | Pan |
| Long-press a camera | Reconnect it |

Buttons on each camera: ⟲ rewind · 📷 screenshot · ● record · ⛶ fullscreen.
The ⓘ button in the header explains everything and runs a quick check of what your device supports.

## Put it on your home screen

Open the page in Chrome on Android, then ⋮ → **Add to Home screen**.
Works in other modern browsers too. Everything lives in the single `index.html`; download it and it also runs offline from your phone's files (the cameras still need internet, of course).

## Sources and credits

- **Webcam streams:** © [Diputación Foral de Gipuzkoa / Gipuzkoako Foru Aldundia](https://www.gipuzkoa.eus/es/web/hondartzak/webcams), Beaches webcams.
  This page only plays the public streams the Diputación publishes on its website. It is an independent hobby project, not affiliated with or endorsed by the Diputación.
- **Tides:** © Instituto Hidrográfico de la Marina (IHM), *Anuario de Mareas*, via its [public tide API](https://ideihm.covam.es/ayuda_api_mareas.html). Reference port: [Pasaia](https://armada.defensa.gob.es/ihm/Aplicaciones/Mareas/puerto_mareas.html?puerto=1). Predictions are indicative and **not for navigation**.
- **Weather and sea conditions:** [Open-Meteo.com](https://open-meteo.com/), data under CC BY 4.0. Wave and water values come from model grid points a few kilometres offshore.

## Built with

- [hls.js](https://github.com/video-dev/hls.js) for live video playback (Apache-2.0)
- [mp4-muxer](https://github.com/Vanilagy/mp4-muxer) for MP4 export (MIT)
- [Macondo](https://fonts.google.com/specimen/Macondo) for the title font (SIL Open Font License 1.1)

These components keep their own licenses; their notices are included inside `index.html`.

## Privacy

No accounts, no tracking, no ads, no server of its own. Screenshots, recordings and time-lapse photos stay on your device.
The page talks directly to the camera server, the IHM and Open-Meteo, and nothing else.

## License

Free to use, share and adapt for **non-commercial** purposes, with credit to this repository.
Licensed under the [PolyForm Noncommercial License 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0); see [`LICENSE`](LICENSE).

> Required Notice: Copyright (c) 2026 mdjmdj (https://github.com/mdjmdj/hondartzak)

Ondo pasa! 🏄
