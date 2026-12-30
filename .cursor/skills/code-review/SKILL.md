---
name: code-review
description: >-
  Review the HTML, CSS, and JavaScript of aledquin.github.io for bugs,
  accessibility, broken links, and maintainability. Use when asked for a code
  review, technical review, or to check a site change before it ships.
---

# Code review

Specialist review of the site source. Report findings and ranked advice. Do not change the site unless the user asked for fixes.

## How to review

1. Read the public HTML, `css/style.css`, `js/main.js`, `js/october.js`, and Reader entry files.
2. Check internal links, asset paths, and missing files such as favicon, robots, sitemap, and gallery images.
3. Check JavaScript event handling, form behavior, and no-JS fallbacks.
4. Check accessibility in code: landmarks, labels, focus, ARIA, reduced motion.
5. If a pull request or diff is in scope, review that change first, then look for regressions in shared chrome.
6. Separate verified bugs from style nits. Quote file paths and short evidence.

## What to score

Give a 1–10 code score and cover:

- Correctness: broken interactions, missing assets, stale counts
- Accessibility: menu, landmarks, focus, hidden content
- Performance: font loading, unused large files, CSS shipped site-wide
- Maintainability: duplicated nav, mixed URL styles, stale docs
- Safety of published files: setup notes, unused media, IDE metadata

## Known checks for this site

Re-verify these; do not assume they are still true:

- `js/main.js` replaces `.nav__toggle` innerHTML on click, then a document click handler can treat the detached icon as an outside click.
- `.fade-in` starts at `opacity: 0` until JavaScript adds `.visible`.
- Contact form only assigns `window.location` to a `mailto:` URL.
- Main pages have no favicon link, canonical tag, or `<main>` landmark.
- `photo.jpg` is unused and large.
- `docs/coding.md` and `docs/learning.md` link to missing `projs/` paths.
- October CSS lives in the shared stylesheet loaded by every page.

## Output

Return:

1. Code score and a one-paragraph verdict
2. Ranked bugs and risks with file paths
3. What is already solid
4. Top code fixes before the next public change
