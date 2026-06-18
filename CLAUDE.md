# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A static marketing/listing website for **Mile High AI Labs** showcasing AI-powered virtual staging, renovation, and design services for real estate. There is **no build step, no framework, no package manager, and no tests** — every page is a hand-written, self-contained `.html` file with all CSS in a `<style>` block and all JS in an inline `<script>` block at the bottom. Images are committed directly to the repo.

## Running / previewing

Open `index.html` directly in a browser, or serve the folder so relative image paths and anchor links resolve cleanly:

```bash
python -m http.server 8000   # then open http://localhost:8000
```

Edits are reflected on browser reload — there is nothing to compile.

## Page structure & navigation graph

- **`index.html`** — the landing page and hub. Sections (linked by anchor): `#about`, `#services`, `#process`, `#listings`, `#testimonials`, `#contact`. It links out to every other page.
- **`tf-virtual-*.html`** — four service detail pages (`staging`, `renovation`, `design`, `remodeling`). Reached from the Services cards on `index.html`; each links back via `index.html#services`.
- **`denver.html`, `littleton.html`, `aurora.html`** — individual property detail pages, named by the property's city so the deployed URL shows the city (not the street address), reached from the Listings carousel on `index.html`; each links back to `index.html`.

When adding a page, wire it into both directions: add the card/link on `index.html` **and** the "back" link on the new page, matching the existing header nav. The real section anchors on `index.html` are `#about`, `#services`, `#process`, `#listings`, `#testimonials`, `#contact`.

## Two shared interactive widgets (copy-paste, not imported)

Because there is no shared JS file, these patterns are duplicated inline in every page that uses them. Keep markup and script in sync when copying:

1. **Hero carousel** — `#heroCarousel img` (toggle `.active` class) + `#cDots span`, auto-advances on `setInterval`. Only on `index.html`.
2. **Before/after comparison slider** — any `.pair-images` container holding `.img-before` (clipped via `clip-path: inset`) over `.img-after`, with a `.slider-divider`/`.slider-handle`. One drag handler at the bottom of the page binds **all** `.pair-images` on the page at once, so adding another slider needs no JS change — just replicate the markup block. Used on `index.html` and the listing pages.

## Design system (kept consistent by convention, not tooling)

All pages repeat the same CSS `:root` custom properties — cream/gold/brown palette (`--cream`, `--gold`, `--brown-dark`, etc.) and the Google Fonts pair **Playfair Display** (serif headings) + **Lato** (sans body). Reuse these variables and fonts rather than introducing new colors/fonts so pages stay visually uniform.

## Image conventions

- Listing photos live in `featured_listing/<Full Property Address>/` and follow a `room(before).ext` / `room(after).ext` naming pattern (some rooms use `room(empty).ext` for the "before" instead). Before/after extensions often differ (e.g. `.jpeg` before, `.png` after) and casing/spaces are inconsistent — **reference the exact on-disk filename** in `src` (paths contain spaces and are used unquoted in HTML, which is fine).
- Each listing folder also has a `.md` file with the property's price, specs, and description copy, and a hero image named after the address.
- Carousel/portfolio and standalone before/after images sit in the repo root and `Carousel/`.

## Known quirks (don't "fix" without checking)

- `denver.html` contains the 354 S Lincoln St property, `littleton.html` the 3471 W Patterson Pl property, and `aurora.html` the 4660 S Idalia St property. Files are named by city, not address, on purpose (clean deploy URLs). If a second listing in the same city is added, these names will collide — disambiguate then (e.g. `denver-2.html` or a neighborhood name).
- `tf-virtual-remodeling.html` and `tf-virtual-remodelling.html` are byte-identical duplicates kept for both spellings. The nav on `index.html` links to the single-`l` `remodeling`; update both if you change one, or confirm the link target before deleting either.
- The service and listing pages link back to `index.html#portfolio`, but **`index.html` has no `#portfolio` section** — the anchor is dead and the jump lands at the top. Don't treat `#portfolio` as a real nav target; either add the section or point these links at an existing anchor if you touch them.
