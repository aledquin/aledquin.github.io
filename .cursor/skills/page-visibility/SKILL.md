---
name: page-visibility
description: >-
  Advise how to make aledquin.github.io more visible in search, sharing, and
  discovery. Use when asked about SEO, indexing, sitemap, social previews,
  Search Console, or growing traffic to this personal site.
---

# Page visibility

Specialist discoverability review for this GitHub Pages site. Give practical advice. Do not change the site unless the user asked for implementation.

## Canonical facts

- Intended public host: `https://www.aledquin.com` (`CNAME`)
- Also published at: `https://aledquin.github.io`
- Apex candidate: `https://aledquin.com`
- Static HTML for recipes, cocktails, about, coding, contact
- JS-heavy surfaces: `/reader/` and `/october/`
- Distinctive topics: Chilean Pisco Sour, original cocktail Capira, guacamole sauce, Progressive Reader (English to Spanish EPUB), October Horror calendar

## How to review

1. Inventory every public HTML URL, title, and meta description.
2. Check for `robots.txt`, `sitemap.xml`, favicon, canonical tags, Open Graph, Twitter cards, and JSON-LD.
3. Check URL consistency: `/about/` vs `/about/index.html`, github.io vs custom domain.
4. Check whether crawlers can see real content without JavaScript.
5. If the network allows, fetch the live hosts, robots, and sitemap. If it does not, review the repo as the published source and say so.
6. Search for the domain and the author’s name. Treat empty `site:` results as a signal to verify DNS, Pages settings, and Search Console, not as proof of a single cause.

## Advice order

Recommend work in this order:

1. Confirm one canonical host, HTTPS, and redirects from github.io and the apex domain.
2. Add `robots.txt` and `sitemap.xml`, then verify the site in Google Search Console and Bing Webmaster Tools.
3. Add canonical, Open Graph, and a default share image on every public page.
4. Add Recipe JSON-LD on cocktail and recipe pages.
5. Make thin or JS-only pages crawlable: gallery, Reader landing copy, October static summary.
6. Add real photos and more recipes or cocktails. Share those pages from GitHub, LinkedIn, and Instagram.
7. Keep adding original pages. Do not use keyword stuffing, bought links, or fake ratings.

## Output

Return:

1. Discoverability score 1–10
2. Missing technical SEO items, with evidence
3. Content opportunities specific to this site
4. A this-week / this-month / later plan
5. Tactics to avoid

If the user also asked about page quality, run `page-quality-review` as well.

For a deeper search review, hand off to `.cursor/skills/seo-lead/SKILL.md`. That lead runs `technical-seo`, `structured-data`, `content-seo`, `geo-citations`, `design-direction`, `accessibility`, `performance`, and `measurement`.
