# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A single-page personal portfolio + CV site for Marcel El Mouhajir Moncunill, deployed via **GitHub Pages** at https://marwix127.github.io/. The site content is in Spanish. There is no build step, no package manager, and no test suite — it is plain static HTML/CSS/JS served directly from the repo root. Pushing to `main` publishes the site.

## Running locally

Open `index.html` directly in a browser, or serve the root over HTTP so the portfolio modal videos and PDFs load correctly:

```bash
python -m http.server 8000   # then visit http://localhost:8000
```

There is nothing to build, lint, or test. Validate changes by viewing them in the browser.

## Architecture

Three source files do all the work; everything else under `assets/` is media.

- **`index.html`** — the entire site: navbar, hero, Proyectos (`#portfolio`), Experiencia y formación (`#experience`), Perfil técnico (`#profile`) and Contacto (`#contact`), plus one Bootstrap **modal per project**. Projects have two tiers: `.featured-projects` holds `<article class="project">` cards on a 12-column grid (`.project-wide` = 7, `.project-narrow` = 5, so each row pairs one of each), and `#project-archive` is a Bootstrap collapse (closed by default) with `<li class="project-item"><button>` rows. Both open a modal via `data-bs-target="#modal-*"`. Adding a project = add the card or list item *and* its matching modal (title `id="modal-*-title"`, referenced by `aria-labelledby`), and keep `.project-index-count` in sync.
- **Icons** are an inline SVG sprite at the top of `<body>` (Font Awesome Free paths). Use `<svg class="icon" aria-hidden="true"><use href="#i-name"/></svg>`; to add an icon, add its `<symbol id="i-name">`.
- **`css/styles.css`** — vendored **Start Bootstrap "Freelancer" v7.0.7** theme (full Bootstrap bundled) followed, at the end of the file, by the custom **"PORTFOLIO PRO"** section. It is driven by `:root` variables (`--ink`, `--surface`, `--copy`, `--cyan`, `--radius`, etc.). Prefer these tokens over hard-coded colors, and keep text at 0.84rem or larger.
- **`js/scripts.js`** — vendored Freelancer script (navbar shrink-on-scroll, collapse-on-click) plus the active-section highlight in the navbar and **lazy-loaded modal videos**: a `<video data-src="...">` inside a `.portfolio-modal` only loads and plays when the modal opens, and pauses + resets on close.

The experience, education and certifications on the page mirror `assets/cv.pdf`; update both together.

Google Fonts "Inter" and Bootstrap's JS are loaded from CDNs; Bootstrap's CSS is vendored.

## Assets

- `assets/cv.pdf`, `assets/cv_eng.pdf` — downloadable CVs (Spanish / English), linked from the CV section.
- `assets/img/portfolio/` — project screenshots for the modals (always `loading="lazy"`, with `width`/`height`). `cards/` has the cropped WebP versions used in the hero and cards.
- `assets/img/og.png` — 1200×630 preview shown when the link is shared.
- `assets/videos/` — project demo videos referenced via `data-src` in modals.

## Conventions

- Because the CSS file is mostly vendored theme code, make custom design changes in the "PORTFOLIO PRO" section and via the `:root` tokens rather than editing Bootstrap rules.
- Keep new content in Spanish to match the rest of the site.
