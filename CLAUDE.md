# ZiliPacker

A client-side **travel packing checklist** static web app, hosted on GitHub Pages.
See [CONTEXT.md](CONTEXT.md) for the full design notes and roadmap.

## Quick facts
- **Stack:** plain HTML/CSS/JS, no build step, no backend.
- **Entry point:** `index.html` (entire app lives here for now).
- **Storage:** localStorage key `zilipacker.v2` holds the full history (up to 10 trips);
  cookie fallback `zilipacker_trip` holds only the active trip, base64-compacted to fit ~4KB.
- **UI:** Hebrew, right-to-left (`dir="rtl"`).
- **Hosting:** GitHub Pages under user `zilinsky-o` → `https://zilinsky-o.github.io/ZiliPacker/`.

## Data model
- `store = { v:2, activeId, trips:[ Trip ] }` — `trips` newest-first, capped at 10.
- `Trip = { id, name, type, created, updated, lists:[ List ] }`.
- `List = { key, name, items:[ {id, label, done} ] }` — three lists per trip: `suitcase`
  (מזוודה), `bag` (תיק גב), and `prep` (הכנות). `ensurePrep()` backfills `prep` onto trips
  created before that list existed.
- `TEMPLATES` (in `index.html`) are immutable built-ins; new trips get independent **copies**,
  so editing a trip never mutates a template. New trips come from a template or a fresh-slate
  copy of a previous trip (items reset to unpacked).

## Conventions
- Single-file by design until it grows enough to justify splitting into separate
  HTML/CSS/JS. Split deliberately, not prematurely.
- Vanilla JS only (ES5-friendly, no framework, no dependencies). Keep it that way unless
  there's a clear reason to add tooling.
- Keep the app fully functional offline / from `file://` — don't introduce anything that
  requires a server.

## Running locally
Just open `index.html` in a browser, or serve the folder with any static server.
