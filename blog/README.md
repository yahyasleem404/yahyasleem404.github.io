# Field Notes — publishing guide

This directory contains the public-facing blog landing page.

## Current foundation

- `index.html` — the blog homepage at `/blog/`.
- `essays/` — individual long-form articles will live here.
- `assets/` — optional blog-specific images and diagrams.

## Adding an essay

For now, create a self-contained HTML file inside `essays/`, for example:

`essays/why-the-sky-is-dark.html`

Use the article template as a starting point and set:
- a descriptive page title;
- a publication date;
- one or more topic labels;
- a concise introduction;
- the essay body, with sources and footnotes where appropriate.

Then add a linked entry to the notebook section in `../index.html`. Keep the newest essay first. Use relative links for images and other files within this blog.

## Editorial direction

Field Notes is an eclectic collection of substantial, carefully written pieces. Topics may cross disciplines; categories are signposts, not boundaries. Prefer clear arguments, precise claims, transparent uncertainty, and citations for factual or scientific claims.

## Hosting

The blog is a static GitHub Pages section. It requires no database, external JavaScript framework, or paid service.
