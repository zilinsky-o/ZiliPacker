# ZiliPacker — Context

A simple, client-side **travel packing checklist** web app. Before each trip you start a
fresh checklist, add the things you need to pack, and tick them off as you go.

## Goals
- Zero backend. Pure static site, hostable on **GitHub Pages**.
- Per-trip checklist: start a new trip → build/load a list → check items off.
- Persist the current trip **in the browser** (localStorage, with a cookie fallback) so a
  reload doesn't lose progress.

## How it works
- **Language:** Hebrew UI, right-to-left.
- **Three lists per trip:** every trip has a **מזוודה** (suitcase), **תיק גב** (bag), and
  **הכנות** (preparations) list. Items can be checked off, removed (this trip only), added,
  and **drag-reordered** (pointer events — works on touch and mouse).
- **Storage:** localStorage key `zilipacker.v2` holds the whole history. The cookie
  `zilipacker_trip` is a fallback that keeps only the **active** trip, base64-compacted to fit
  the ~4KB cookie ceiling (full history needs localStorage).
- **Data shape:** `store = { v:2, activeId, trips:[ { id, name, type, created, updated,
  lists:[ { key, name, items:[ {id,label,done} ] } ] } ] }`; `trips` is newest-first, capped
  at 10.
- **New trips:** start from a built-in template (currently *טיול עסקים סטנדרטי*) or as a
  fresh-slate **copy** of a previous trip (items + placement copied, all reset to unpacked).
  Templates are immutable; trips always get independent copies.
- **History:** view any past trip, open it as the active one, or delete it.
- **Progress:** an overall bar (`done מתוך total`) plus a per-list badge and bar.

## Project layout
- `index.html` — entire app (markup, styles, logic) in one self-contained file.
- `CONTEXT.md` — this file.

> Single-file by design for now. Split into separate HTML/CSS/JS once it grows enough to
> justify it.

## Roadmap ideas (not built yet)
- More trip templates beyond the standard business trip (beach, ski, weekend…).
- Categories / sections within a list (clothes, electronics, documents).
- Export / import a trip; shareable templates.
- Item quantities (e.g. 3 × t-shirt).

Done: per-trip history (up to 10), two lists per trip, drag-reorder, copy-previous-trip,
template-based creation.

## Hosting
Intended for GitHub Pages under user `zilinsky-o`. Once the repo is pushed and Pages is
enabled (serve from the default branch root), it will be live at
`https://zilinsky-o.github.io/ZiliPacker/`.
