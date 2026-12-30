---
name: ui-review
description: >-
  Review the rendered UI of aledquin.github.io on desktop and mobile. Use when
  asked for a UI review, visual review, layout check, mobile check, or
  first-impression review of this personal site.
---

# UI review

Specialist review of the pages as a visitor sees them. Report findings and ranked advice. Do not change the site unless the user asked for fixes.

## How to review

1. Serve the repo locally if the live host is unreachable.
2. Open every public page at desktop (~1280px) and mobile (~390px):
   `/`, `/about/`, `/cocktails/`, `/cocktails/pisco-sour.html`, `/cocktails/capira.html`, `/recipes/`, `/recipes/guacamole.html`, `/coding/`, `/reader/`, `/october/`, `/gallery/`, `/contact/`
3. Click the real flows: nav, Explore cards, Recently shared cards, mobile menu, contact form, gallery, Reader, October tabs and filters.
4. On mobile, tap the hamburger icon itself, then a menu link, then outside the menu.
5. Save screenshots of home desktop, home mobile with the menu, gallery, one recipe page, contact, Reader, and October.

## What to score

Give a 1–10 UI score and cover:

- First impression: hero, photography, brand, unfinished pages
- Layout: spacing, orphan cards, overflow, long mobile scrolls
- Navigation: desktop nav, mobile menu, active states, dead ends
- Components: cards, forms, buttons, empty states
- Consistency: Reader and October vs the rest of the site
- Motion and feedback: fade-in, form submit, menu open and close

## Known checks for this site

Re-verify these; do not assume they are still true:

- Mobile menu can fail when the hamburger icon itself is tapped.
- Cards use emoji instead of photos. The Pisco Sour card uses a beer-mug emoji.
- Gallery still shows a placeholder and setup instructions.
- Contact submit gives no on-page confirmation.
- Reader has no site header or back link, and shows developer log copy.
- Home Explore grid has 7 cards, which leaves an orphan row on desktop.

## Output

Return:

1. UI score and a one-paragraph verdict
2. Page-by-page desktop and mobile findings
3. Interaction bugs with repro steps
4. Screenshot paths
5. Top UI fixes by first-impression impact

For style direction, also use the `design-direction` subagent in `.cursor/agents/design-direction.md`. Keep the current editorial look unless the user asks to restyle the site.
