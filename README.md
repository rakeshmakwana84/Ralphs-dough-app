# Ralph's — Dough Calculator

A mobile-first, offline-ready web app for Ralph's poolish + sourdough pizza dough.

**Live app:** https://rakeshmakwana84.github.io/Ralphs-dough-app/

- Scales the recipe by number of balls and ball weight (with a 1.25% bowl-loss buffer)
- Ingredient swaps (sweetener, yeast type, flour blend) and hand / spiral-mixer methods
- Tap-to-tick ingredients and steps, with built-in timers
- Water temperature calculator, dough temp check, bake-day planner (with calendar reminders)
- Bake sequence timer and a bake log saved on your phone
- °F / °C switch and Keep Screen Awake

## Install on your phone
- **iPhone (Safari):** Share → Add to Home Screen
- **Android (Chrome):** ⋮ → Install app

Open it once while online and it will work offline after that.

## Files
- `index.html` — the whole app (HTML, CSS and JS in one file)
- `sw.js` — service worker that caches the app for offline use
