# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A personal site for Alex Baxendale, published via GitHub Pages at the custom domain `www.baxendale.me` (see `CNAME`). The root (`index.html`) is a single-page portfolio/resume. `/playground/` lists personal projects; one of them is `/games/`, a separate section hosting small single-page games. Navigation runs Home → Playground → Games → individual game, and each page's back link points one level up. There is no build system, package manager, framework, or test suite — every page is one self-contained HTML file.

## Repository structure

- `index.html` — the resume site: markup, `<style>` CSS, and vanilla `<script>` JS all inline in one file. No external JS/CSS files, no assets directory.
- `playground/index.html` — personal projects page, linked from the home page nav. Styled to match the resume site (same `:root` tokens, fonts, nav and footer, copied in since pages share no CSS). Projects are `<li>` cards in `.projects`: a live project is an `<a class="project">` with a `.status.live` pill; an unreleased one is a non-link `<div class="project soon">` with a `.status.soon` pill. If the resume site's palette or fonts change, update this page to match.
- `games/index.html` — lightweight landing page at `/games/` listing the games below as cards. Add a new `<li><a class="card">` entry here whenever a game is added; keep it index-page-only (no game logic).
- `games/imposter/index.html` — "Imposter", a standalone party word-game SPA served at `/games/imposter/`. Entirely unrelated to the resume site: its own palette (cobalt/yellow/red, `Fredoka`/`Nunito` fonts) and its own inline JS, with no shared CSS or markup with `index.html` or `games/index.html`. Originally authored as a claude.ai Artifact; treat it as a vendored single-file app — edit it in place, don't try to merge its styles/conventions into the resume site's.
  - State: `render()` redraws `#app` from `state` on every change and calls `save()`. Players/settings persist in `localStorage` (`imposter.v1`); the in-progress round persists in `sessionStorage` (`imposter.round.v1`) so a mobile tab reload mid-round doesn't lose the deal.
  - Accessibility: `render()` restores keyboard focus to the same `[data-act]`/`[data-v]` control, and on a screen change moves focus to that screen's `[data-focus]` heading. The card's two faces toggle `aria-hidden` so screen readers only read the visible side. Keep these hooks when adding screens or controls.
- Each new game under `/games` should get its own subdirectory (`games/<name>/index.html`) following the `imposter` pattern, plus a card added to `games/index.html` and an entry in `sitemap.xml` (use the trailing-slash URL, which is what GitHub Pages serves without a redirect).
- In the games pages, define colours as plain custom properties with a `prefers-color-scheme: dark` override. Don't use CSS `light-dark()`: iOS Safari before 17.5 doesn't support it, and every colour fails at once.
- `404.html` — standalone branded 404 page served by GitHub Pages for unmatched paths. Not linked from nav; kept intentionally lightweight (own minimal inline styles, no shared assets with `index.html`).
- `CNAME` — GitHub Pages custom domain config (`www.baxendale.me`). Only touch this if changing the custom domain.
- `robots.txt` / `sitemap.xml` — basic SEO plumbing for the public URLs. Update `sitemap.xml`'s `<loc>` entries only if the domain changes; add a new `<url>` entry if more top-level pages are added.
- `README.md` — brief project overview and local preview/deploy instructions for humans.

There is no `src/`, no build output directory, and no dependency manifest (no `package.json`).

## Development workflow

There is no build, lint, or test tooling — edit `index.html` directly.

- **Preview locally**: open `index.html` directly in a browser, or serve it (e.g. `python3 -m http.server`) from the repo root to test with correct relative paths.
- **Deploy**: GitHub Pages serves directly from the `main` branch root — pushing to `main` (or merging into it) is the deployment step. There is no CI/build pipeline.

## Architecture notes

These notes describe the resume site (`index.html`); the `games/` section is independent and documented above. Everything in the resume site lives in `index.html` as a single document:

- **CSS custom properties** (`:root` in the `<style>` block) define the color palette (navy/cyan dark theme), fonts (`IBM Plex Mono` for labels/mono text, `Outfit` for headings/body), loaded via Google Fonts `<link>` tags.
- **Sections are identified by id** (`#about`, `#experience`, `#certifications`, `#contact`) and correspond 1:1 to the in-page nav links — if adding/renaming a section, update both the `<nav>` links and the section `id`. The last nav item, `li.nav-pg` → `/playground/`, is a page link rather than a section anchor. Below 900px every other nav link is hidden, so it's the only nav item on phones.
- **Content structure**: hero → about (with skill bars and domain grid) → experience (timeline of `.tl-item` entries, newest first) → certifications (grid of `.cert` cards) → contact → footer.
- **Inline `<script>` at the bottom** handles three independent behaviors via `IntersectionObserver`: timeline item reveal-on-scroll (`.tl-item.visible`), skill bar fill animation (`.skill-fill`, driven by the `--w` CSS variable set inline per bar), and nav link active-state highlighting on scroll.
- Responsive breakpoints are handled with plain media queries (`900px`, `500px`) at the end of the `<style>` block — no CSS framework.
- A `prefers-reduced-motion` media query near the end of the `<style>` block collapses all animations/transitions to near-instant for users who request it — keep this in sync if new animated elements are added.
- `<head>` carries `<meta name="description">`, Open Graph, and Twitter Card tags plus an inline SVG data-URI favicon (no separate image asset) — update the description tags if the tagline/role changes so they stay consistent with the hero copy.

When editing content (e.g. adding a new job to the experience timeline or a new certification), follow the existing markup pattern for that section (`.tl-item` / `.cert`) rather than introducing new structures, and keep the resume data (roles, dates, certifications) accurate and internally consistent since this is a live CV.
