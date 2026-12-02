# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A personal site for Alex Baxendale, published via GitHub Pages at the custom domain `alex.baxendale.me` (see `CNAME`). The root (`index.html`) is a single-page professional profile (deliberately lighter than a CV). `/playground/` lists personal projects; one of them is `/games/`, a separate section hosting small single-page games. Navigation runs Home → Playground → Games → individual game, and each page's back link points one level up. There is no build system, package manager, framework, or test suite — every page is one self-contained HTML file. The one exception is the Imposter game, which also ships the files that make it an installable progressive web app (see below).

## Repository structure

- `index.html` — the profile page: markup and `<style>` CSS inline in one file, with no JavaScript. No external JS/CSS files, no assets directory.
- `playground/index.html` — personal projects page, linked from the home page nav. Styled to match the profile page (same `:root` tokens, fonts, nav and footer, copied in since pages share no CSS). Projects are `<li>` cards in `.projects`: a live project is an `<a class="project">` with a `.status.live` pill; an unreleased one is a non-link `<div class="project soon">` with a `.status.soon` pill. If the resume site's palette or fonts change, update this page to match.
- `games/index.html` — lightweight landing page at `/games/` listing the games below as cards. Add a new `<li><a class="card">` entry here whenever a game is added; keep it index-page-only (no game logic).
- `games/imposter/index.html` — "Imposter", a standalone party word-game SPA served at `/games/imposter/`. Entirely unrelated to the resume site: its own palette (cobalt/yellow/red, `Fredoka`/`Nunito` fonts) and its own inline JS, with no shared CSS or markup with `index.html` or `games/index.html`. Originally authored as a claude.ai Artifact; treat it as a vendored single-file app — edit it in place, don't try to merge its styles/conventions into the resume site's.
  - State: `render()` redraws `#app` from `state` on every change and calls `save()`. Players/settings persist in `localStorage` (`imposter.v1`); the in-progress round persists in `sessionStorage` (`imposter.round.v1`) so a mobile tab reload mid-round doesn't lose the deal.
  - Accessibility: `render()` restores keyboard focus to the same `[data-act]`/`[data-v]` control, and on a screen change moves focus to that screen's `[data-focus]` heading. The card's two faces toggle `aria-hidden` so screen readers only read the visible side. Keep these hooks when adding screens or controls.
  - Progressive web app: `manifest.webmanifest` (scope and start URL `./`, standalone display, cobalt theme), `sw.js` and `icons/` sit beside `index.html`. The service worker is registered from `sw.js`, so its scope is `/games/imposter/` only and it never touches the rest of the site.
    - Caching: the page is network-first with a 3.5s fallback to the cached copy, so a deploy shows up on the next online load but the game still opens offline or on a poor connection. Google Fonts are stale-while-revalidate in their own cache (`imposter-fonts`). Same-scope files (manifest, icons) are cache-first. **Bump `VERSION` in `sw.js` whenever a precached file other than the page changes** (icons, manifest), or installed copies keep the old one.
    - Icons: `icons/icon.svg` (rounded, the "any" icon) and `icons/icon-maskable.svg` (full-bleed, artwork inside the 80% safe zone) are the sources. The PNGs (`icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, and `apple-touch-icon.png` at 180px from the maskable source) are rendered from them at exact size; re-render them after editing an SVG.
    - Install UI: the game catches `beforeinstallprompt` and shows an "Install as an app" button on the setup screen; on iPhone/iPad it shows a one-line Add to Home Screen tip instead. When running installed (`display-mode: standalone` or `navigator.standalone`), the "← All games" back link and the tip are hidden, because navigating out of scope would leave the app.
- Each new game under `/games` should get its own subdirectory (`games/<name>/index.html`) following the `imposter` pattern, plus a card added to `games/index.html` and an entry in `sitemap.xml` (use the trailing-slash URL, which is what GitHub Pages serves without a redirect).
- In the games pages, define colours as plain custom properties with a `prefers-color-scheme: dark` override. Don't use CSS `light-dark()`: iOS Safari before 17.5 doesn't support it, and every colour fails at once.
- `404.html` — standalone branded 404 page served by GitHub Pages for unmatched paths. Not linked from nav; kept intentionally lightweight (own minimal inline styles in the profile page's palette, no shared assets with `index.html`).
- `CNAME` — GitHub Pages custom domain config (`alex.baxendale.me`). Only touch this if changing the custom domain.
  - DNS is on Cloudflare. `alex` is a DNS-only CNAME to `alexbax1.github.io`; keep it unproxied so GitHub can issue and renew its HTTPS certificate. `www.baxendale.me` and the apex `baxendale.me` are proxied and 301-redirect to `https://alex.baxendale.me` (path and query kept) through a Cloudflare redirect rule. GitHub Pages only auto-redirects between apex and `www`, so this redirect can't live in the repo. Email (`alex@baxendale.me`) uses the apex MX records and is unaffected.
  - Changing the domain resets per-origin browser data. Imposter's saved players and its installed app are tied to the old address, so players need to reinstall from the new one.
- `robots.txt` / `sitemap.xml` — basic SEO plumbing for the public URLs. Update `sitemap.xml`'s `<loc>` entries only if the domain changes; add a new `<url>` entry if more top-level pages are added.
- `README.md` — brief project overview and local preview/deploy instructions for humans.

There is no `src/`, no build output directory, and no dependency manifest (no `package.json`).

## Development workflow

There is no build, lint, or test tooling — edit the HTML files directly.

- **Preview locally**: open `index.html` directly in a browser, or serve it (e.g. `python3 -m http.server`) from the repo root to test with correct relative paths.
- **Deploy**: GitHub Pages serves directly from the `main` branch root — pushing to `main` (or merging into it) is the deployment step. There is no CI/build pipeline.

## Architecture notes

These notes describe the profile page (`index.html`); the `games/` section is independent and documented above. Everything lives in `index.html` as a single document with no JavaScript:

- **Style ("refined dark")**: `:root` tokens define the palette (`--bg` navy, `--panel`, `--line`, text tones, `--accent` cyan) and fonts: `Outfit` for text, `IBM Plex Mono` only for dates and years, and `Fredoka` only for the word "Playground" (loaded with `&text=Playground` so the font file is tiny). Body text is 16px. Colours are plain hex values, not `light-dark()`; the site is dark-only (`color-scheme: dark`).
- **Content structure**: nav → hero (role line, name, profile paragraph, contact panel with email, LinkedIn and location) → `#approach` (statement, 3 traits, then 6 focus areas) → `#career` → `#certifications` → footer. Nav links are in-page anchors except the last, `a.pg` → `/playground/`, a pill with a 🧩 and the Fredoka font, which is meant to stand out gently.
- **Tone and content rules** (the owner's choices): keep it a light profile rather than a CV. Say little about day-to-day work at the current employer: no programme names, regulators, audits or customer numbers, and no "available for roles" wording. Don't publish a phone number; email and LinkedIn are the contact routes. Keep "Office of the CTO" in the role line. Under Flutter Entertainment, list only the brands PokerStars, Sky Bet, Paddy Power and Betfair. Each employer gets years, a sector, a title and one short summary line.
- **Career timeline**: each employer has its own colour token (`--c-flutter`, `--c-morrisons`, …), used by its bar segment and its row's `.dot` via `--c`; keep the colours clearly distinct from each other. Segment widths are `flex-grow` values in months (`--m`), and the year ticks are positioned as `--m / --total` where `--total` (on `.chart`) is the months from Oct 2004 to the end of the bar. An unstyled `<span style="--m: 8">` is a deliberate gap (2006). To add time or a role, update Flutter's `--m`, `--total` and the ticks together.
- **Certifications**: two groups. "Recent" (5) and "Earlier in my career" (4: VMware, Microsoft MCSE/MCSA, Cisco). Keep the label "Recent" rather than "Current", since some 2020 certifications may have lapsed.
- Layout is fluid with `flex-wrap` and `repeat(auto-fit, minmax(min(100%, Npx), 1fr))` grids, so there are no width breakpoints. Use the `min(100%, …)` form for new grids to avoid sideways scrolling on phones.
- A `prefers-reduced-motion` block at the end of the `<style>` block disables smooth scrolling and transitions.
- `<head>` carries `<meta name="description">`, Open Graph and Twitter Card tags, plus an inline SVG data-URI favicon. Update the description tags if the role line or profile changes.
