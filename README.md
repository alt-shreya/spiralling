# 🌀 Spiralling

**A pocket map for overthinking.** You tap a thought onto a 2×2 grid: how dangerous it *feels* on one axis, and how dangerous it *actually is* on the other. Over time you can see where your alarms tend to go off.

It's an installable PWA. No accounts, no backend, no build step. Everything stays on your phone.

## The idea

The grid borrows from **signal detection theory**, the way psychologists describe an alarm system that can be right or wrong in two directions:

|                          | Feels safe                     | Feels dangerous             |
| ------------------------ | ------------------------------ | --------------------------- |
| **Actually dangerous**   | 🙈 **Blind Spot**: missed signal | 🚨 **Real Alarm**: alarm is right |
| **Actually safe**        | 🌿 **Settled**: calm & correct  | 🌀 **The Spiral**: false alarm  |

Most overthinking lives in the bottom-right square. A loud alarm going off about something that isn't really a threat. Each zone explains what tends to be going on there and suggests one small thing to try.

## Features

- **Tap to plot, drag to fine-tune.** Logging a moment takes about two seconds.
- **Tags** (social, money, health, relationships, future…) and an optional note.
- **"After" re-plots.** Revisit an entry later and see whether it moved zones once you'd calmed down.
- **Patterns view.** How your entries spread across the zones, and what time of day spirals tend to show up.
- **Journal.** A dated list of every moment, grouped by Today / Yesterday / earlier.
- **Offline & installable.** A service worker caches the app, so it opens like a native app from your home screen.
- **Private by design.** Data lives in `localStorage` under `spiralling:v1`. Export/import JSON for backups.

## Try it

Open the app with `?demo` at the end of the URL to load fake data. Nothing in demo mode gets saved.

## Run it / deploy it

It's plain HTML, CSS and JS, so any static host works.

```bash
# local
npx serve .          # or: python3 -m http.server

# Netlify: drag this folder onto "Deploy manually"
```

Open it over HTTPS on your phone, then use your browser's menu → **Install app**.

## Files

```
index.html             app shell
styles.css             styles (zone colours live in CSS variables)
app.js                 everything else: zones, plotting, journal, stats, import/export
sw.js                  offline cache
manifest.webmanifest   PWA install metadata
*.png                  icons (including maskable + apple-touch)
```

## Why I built it

I wanted something lighter than a journaling app and more honest than "just stop worrying." Putting a thought on a grid makes you answer one question: *is this actually dangerous, or does it just feel that way?* Often, answering that is enough.

---

*Not a medical tool. If things feel heavier than a grid can hold, please talk to someone you trust or a professional.*
