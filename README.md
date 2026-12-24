# Lines in Still Water

Travel, technology, and life.

A personal editorial blog about travel, architecture, tools, and web development. Astro generates the static site, and GitHub Actions deploys it to GitHub Pages at <https://negitorowarship.github.io/>.

## Stack

- Astro
- Markdown Content Collections
- GitHub Actions
- GitHub Pages

## Local development

```sh
pnpm install
pnpm dev
```

Run the production checks with:

```sh
pnpm build
pnpm preview
```

## Writing

Add articles as Markdown files in `src/content/blog`. Set `draft: true` in the front matter for anything that is not ready to publish.

Categories are generated automatically from published articles. Use a lowercase URL-friendly value such as `books` or `field-notes`; its navigation link and archive page will be created during the build. Categories without a published article are not generated.

```yaml
---
title: Article title
description: A short summary of the article
pubDate: 2026-08-11
cover: ./assets/article-slug/cover.webp
coverAlt: A concise description of the cover image
category: notes
language: en
tags:
  - Astro
draft: true
---
```

The featured article's `cover` image is also used as the home-page hero. Its path is relative to the article file.

## Deployment

Every push to `main` runs `.github/workflows/deploy.yml`, which builds the site
and publishes `dist/` to GitHub Pages. The repository has to keep the name
`NegitoroWarship.github.io`: that is what makes Pages serve the site from the
root of `negitorowarship.github.io`, where crawlers look for `robots.txt`.

The deployed origin is baked into `astro.config.mjs` rather than supplied as a
build variable, so a missing or malformed setting cannot silently publish wrong
canonical URLs. `SITE_URL` overrides it, which is all a move to a custom domain
needs.

`public/googleccfef788482526c7.html` and the `google-site-verification` meta tag
prove ownership of the site to Google Search Console. Removing them drops the
property.

`src/pages/blog/` redirects the site's first address, `/blog/…`, to the same
pages at the root.

## Visual direction

The visual system combines Tropical Modernism with the stillness of monsoon season: rice-paper ivory, rain green, teak, faded indigo, and muted clay. The hero and social artwork are original AI-generated assets created for this project.
