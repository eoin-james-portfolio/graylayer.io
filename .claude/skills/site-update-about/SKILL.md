---
name: site-update-about
description: Use when editing the About page of graylayer.io (bio prose, skills, links), which lives in src/content/about.md.
---

# site-update-about

The About page is `src/content/about.md`: frontmatter for structured fields, Markdown body for the prose bio.

## Fields

```md
---
name: Eoin Mc Allister
title: Applied Machine Learning Engineer
location: Dublin, Ireland
skills:
  - label: Modelling
    items: [PyTorch, XGBoost]
links:
  - { label: GitHub, url: "https://github.com/eoin-james-portfolio" }
---

Bio prose in Markdown.
```

All of `name`, `title`, `location`, `skills` and `links` are required (schema in `src/content.config.ts`). The footer picks the `GitHub` and `LinkedIn` labels from `links`, so keep those labels exact.

## Steps

1. Branch and issue as in `site-new-project`.
2. Edit `src/content/about.md`. Only state what the owner gave you; do not invent roles, dates or numbers.
3. `npx astro check`, `npm run build`, view `/about/` with `npm run dev` and the footer on any page.
4. Commit `docs(about): <what changed>`, then push and open a PR with `gh pr create`.

## What goes on the page

Prose, skills and profile links only.