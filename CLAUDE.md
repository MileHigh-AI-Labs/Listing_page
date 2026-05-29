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
- **`345-s-lincoln-st.html`, `3471-w-patterson-pl.html`, `4660-s-idalia-street.html`** — individual property detail pages, reached from the Listings carousel on `index.html`; each links back to `index.html`.

When adding a page, wire it into both directions: add the card/link on `index.html` **and** the "back" link on the new page, matching the existing header nav (`index.html#about`, `#services`, `#listings`, `#portfolio`, `#contact`).

## Two shared interactive widgets (copy-paste, not imported)

Because there is no shared JS file, these patterns are duplicated inline in every page that uses them. Keep markup and script in sync when copying:

1. **Hero carousel** — `#heroCarousel img` (toggle `.active` class) + `#cDots span`, auto-advances on `setInterval`. Only on `index.html`.
2. **Before/after comparison slider** — any `.pair-images` container holding `.img-before` (clipped via `clip-path: inset`) over `.img-after`, with a `.slider-divider`/`.slider-handle`. One drag handler at the bottom of the page binds **all** `.pair-images` on the page at once, so adding another slider needs no JS change — just replicate the markup block. Used on `index.html` and the listing pages.

## Design system (kept consistent by convention, not tooling)

All pages repeat the same CSS `:root` custom properties — cream/gold/brown palette (`--cream`, `--gold`, `--brown-dark`, etc.) and the Google Fonts pair **Playfair Display** (serif headings) + **Lato** (sans body). Reuse these variables and fonts rather than introducing new colors/fonts so pages stay visually uniform.

## Image conventions

- Listing photos live in `featured_listing/<Full Property Address>/` and follow a `room(before).ext` / `room(after).ext` naming pattern. Before/after extensions often differ (e.g. `.jpeg` before, `.png` after) and casing/spaces are inconsistent — **reference the exact on-disk filename** in `src` (paths contain spaces and are used unquoted in HTML, which is fine).
- Each listing folder also has a `.md` file with the property's price, specs, and description copy, and a hero image named after the address.
- Carousel/portfolio and standalone before/after images sit in the repo root and `Carousel/`.

## Known quirks (don't "fix" without checking)

- `345-s-lincoln-st.html` intentionally contains the **354** S Lincoln St property (filename digit mismatch is pre-existing; the link in `index.html` and the file agree).
- `tf-virtual-remodeling.html` and `tf-virtual-remodelling.html` are byte-identical duplicates kept for both spellings. Update both if you change one, or confirm which the nav actually links to before deleting either.
