---
name: page-quality-review
description: >-
  Review the visual, content, accessibility, and technical quality of
  aledquin.github.io. Use when asked to review page quality, UX, unfinished
  pages, mobile issues, or first-impression problems on this personal site.
---

# Page quality review

Specialist review of this GitHub Pages site. Report findings and ranked advice. Do not change the site unless the user asked for fixes.

## Site map

Public pages:

- `/` home
- `/about/`
- `/cocktails/`, `/cocktails/pisco-sour.html`, `/cocktails/capira.html`
- `/recipes/`, `/recipes/guacamole.html`
- `/coding/`
- `/reader/` Progressive Reader app
- `/october/` October Horror
- `/gallery/`
- `/contact/`

Shared chrome lives in each HTML file, `css/style.css`, and `js/main.js`. Canonical host in `CNAME` is `www.aledquin.com`.

## How to review

1. Read the HTML, CSS, and JS. Note titles, descriptions, landmarks, images, forms, and placeholders.
2. Serve the repo locally if the live host is unreachable, then open every public page at desktop (~1280px) and mobile (~390px).
3. Exercise the real flows: nav, Explore cards, Recently shared cards, mobile menu, contact form, gallery, reader, October.
4. Separate verified bugs from polish. Quote file paths and short evidence.

## What to score

Give a 1–10 quality score and cover:

- First impression: photography, hero, brand, unfinished pages
- Mobile: hamburger, overflow, long scrolls, tap targets
- Content: thin lists, placeholder copy, maintainer notes shown to visitors
- Trust: contact form behavior, missing favicon, dead ends
- Accessibility: landmarks, skip link, focus, no-JS visibility, contrast
- Consistency: Reader and October vs the rest of the site

## Known checks for this site

Re-verify these; do not assume they are still true:

- Mobile menu: `js/main.js` replaces `.nav__toggle` innerHTML on click, then a document click handler can treat the detached icon as an outside click and close the menu immediately.
- `.fade-in` starts at `opacity: 0` until JS adds `.visible`.
- Gallery is a “Photos coming soon” placeholder and shows setup instructions.
- Cards use emoji instead of photos. `photo.jpg` in the repo root is unused.
- Contact form only opens `mailto:` and shows no on-page confirmation.
- Main site pages have no favicon, Open Graph tags, or `<main>` landmark.
- Reader has no site header or back link.

## Output

Return:

1. Quality score and a one-paragraph verdict
2. Ranked issues with evidence
3. What is already good
4. Top fixes by first-impression impact

If the user also asked about search or sharing, run `page-visibility` as well.
