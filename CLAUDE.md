# ZiliPacker

A client-side **travel packing checklist** static web app, hosted on GitHub Pages.
See [CONTEXT.md](CONTEXT.md) for the full design notes and roadmap.

## Quick facts
- **Stack:** plain HTML/CSS/JS, no build step, no backend.
- **Entry point:** `index.html` (entire app lives here for now).
- **Storage:** localStorage key `zilipacker.trip`, cookie fallback `zilipacker_trip`.
- **Hosting:** GitHub Pages under user `zilinsky-o` → `https://zilinsky-o.github.io/ZiliPacker/`.

## Conventions
- Single-file by design until it grows enough to justify splitting into separate
  HTML/CSS/JS. Split deliberately, not prematurely.
- Vanilla JS only (ES5-friendly, no framework, no dependencies). Keep it that way unless
  there's a clear reason to add tooling.
- Keep the app fully functional offline / from `file://` — don't introduce anything that
  requires a server.

## Running locally
Just open `index.html` in a browser, or serve the folder with any static server.
