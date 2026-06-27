# ZiliPacker — Context

A simple, client-side **travel packing checklist** web app. Before each trip you start a
fresh checklist, add the things you need to pack, and tick them off as you go.

## Goals
- Zero backend. Pure static site, hostable on **GitHub Pages**.
- Per-trip checklist: start a new trip → build/load a list → check items off.
- Persist the current trip **in the browser** (localStorage, with a cookie fallback) so a
  reload doesn't lose progress.

## How it works
- **Storage:** the active trip is saved under localStorage key `zilipacker.trip`. If
  localStorage is unavailable, it falls back to a cookie (`zilipacker_trip`). Ending a trip
  clears both.
- **Trip shape:** `{ name, created (ISO), items: [{ id, label, done }] }`.
- **Essentials:** a built-in `DEFAULTS` list (passport, charger, toiletries…) can be added
  with one click; duplicates (case-insensitive) are skipped.
- **Progress:** a bar shows `done / total` packed.

## Project layout
- `index.html` — entire app (markup, styles, logic) in one self-contained file.
- `CONTEXT.md` — this file.

> Single-file by design for now. Split into separate HTML/CSS/JS once it grows enough to
> justify it.

## Roadmap ideas (not built yet)
- Keep a history of past trips instead of only the active one.
- Categories / sections (clothes, electronics, documents).
- Export / import a list; shareable templates.
- Reorder items; reusable per-trip templates.

## Hosting
Intended for GitHub Pages under user `zilinsky-o`. Once the repo is pushed and Pages is
enabled (serve from the default branch root), it will be live at
`https://zilinsky-o.github.io/ZiliPacker/`.
