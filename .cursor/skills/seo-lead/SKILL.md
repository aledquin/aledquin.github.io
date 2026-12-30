---
name: seo-lead
description: >-
  Lead a search, design, and visibility review of aledquin.github.io with the
  SEO subagents. Use when asked about SEO, rankings, Search Console, AI
  citations, design style, or how to make www.aledquin.com easier to find.
---

# SEO lead

Coordinate the search and discovery team for this personal site. The owner does not know web design or SEO, so the final advice should name one direction and a short ordered plan.

Run these subagents in parallel when possible:

1. `technical-seo`
2. `structured-data`
3. `content-seo`
4. `geo-citations`
5. `design-direction`
6. `accessibility`
7. `performance`
8. `measurement`

Their instructions live in `.cursor/agents/`.

Also run the existing review skills when the user asked for a full site review:

- `ui-review`
- `code-review`
- `page-quality-review`
- `page-visibility`

## Combine the results

Rank the work in this order:

1. Pages a crawler or a visitor cannot see properly
2. Titles, descriptions, canonical URLs, and share previews
3. Structured data that matches the visible page
4. Content worth finding: recipes, cocktails, Reader, October
5. Design, accessibility, and speed work that makes those pages trustworthy
6. Search Console and Bing setup, which the owner completes outside the repository

Keep the current editorial direction: warm paper colors, Playfair Display headings, Inter body text, and real photos once they exist. Use a quiet list layout on Coding and on recipe indexes. Leave out glass effects, neobrutalism, and a 3D homepage.

Do not change the site unless the user asked for implementation.
Do not invent rankings, traffic, ratings, or Search Console data.

## Output

Return one combined report:

1. Discoverability score and verdict
2. Specialist findings with evidence
3. This week, this month, and later
4. Design direction to keep
5. Tactics to avoid
