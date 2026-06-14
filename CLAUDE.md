# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A Valentine's Day-themed static website deployed to GitHub Pages via Jekyll. The site displays a themed layout with a central GIF, a photo gallery, and interactive buttons.

## Architecture

This is a plain static website — no build tools, no package manager, no frameworks.

- `index.html` — Main page structure (currently unpopulated; CSS classes below define expected layout)
- `styles.css` — All styling; defines the full layout hierarchy
- `script.js` — JavaScript interactivity (currently unpopulated)
- `.github/workflows/jekyll-gh-pages.yml` — Deploys to GitHub Pages on every push to `main`

### CSS Layout Hierarchy

The HTML in `index.html` must use these classes to match the existing stylesheet:

```
.container       — centers text, wraps everything
  .content       — flexbox column, holds main content
    .center-gif  — 300px-wide GIF image
    .photos      — flexbox row of photos (images render at 150px wide)
    .buttons     — button group (#ff3366 pink background)
  .footer        — absolute-positioned bottom footer
```

**Color palette:** background `#e0aaff` (light purple), primary accent `#ff3366` (pink), hover `#ff6699`.

## Deployment

Pushes to `main` automatically trigger the GitHub Pages workflow (Jekyll build + deploy). There is no local build step — open `index.html` directly in a browser to develop locally.

## Branch Convention

Feature work happens on branches; the `main` branch triggers live deployment.
