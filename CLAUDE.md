# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A single-page personal portfolio/resume site for Alex Baxendale, published via GitHub Pages at the custom domain `www.baxendale.me` (see `CNAME`). There is no build system, package manager, framework, or test suite — the entire site is one self-contained file.

## Repository structure

- `index.html` — the entire site: markup, `<style>` CSS, and vanilla `<script>` JS all inline in one file. No external JS/CSS files, no assets directory.
- `CNAME` — GitHub Pages custom domain config (`www.baxendale.me`). Only touch this if changing the custom domain.

There is no `src/`, no build output directory, and no dependency manifest (no `package.json`).

## Development workflow

There is no build, lint, or test tooling — edit `index.html` directly.

- **Preview locally**: open `index.html` directly in a browser, or serve it (e.g. `python3 -m http.server`) from the repo root to test with correct relative paths.
- **Deploy**: GitHub Pages serves directly from the `main` branch root — pushing to `main` (or merging into it) is the deployment step. There is no CI/build pipeline.

## Architecture notes

Everything lives in `index.html` as a single document:

- **CSS custom properties** (`:root` in the `<style>` block) define the color palette (navy/cyan dark theme), fonts (`IBM Plex Mono` for labels/mono text, `Outfit` for headings/body), loaded via Google Fonts `<link>` tags.
- **Sections are identified by id** (`#about`, `#experience`, `#certifications`, `#contact`) and correspond 1:1 to the nav links — if adding/renaming a section, update both the `<nav>` links and the section `id`.
- **Content structure**: hero → about (with skill bars and domain grid) → experience (timeline of `.tl-item` entries, newest first) → certifications (grid of `.cert` cards) → contact → footer.
- **Inline `<script>` at the bottom** handles three independent behaviors via `IntersectionObserver`: timeline item reveal-on-scroll (`.tl-item.visible`), skill bar fill animation (`.skill-fill`, driven by the `--w` CSS variable set inline per bar), and nav link active-state highlighting on scroll.
- Responsive breakpoints are handled with plain media queries (`900px`, `500px`) at the end of the `<style>` block — no CSS framework.

When editing content (e.g. adding a new job to the experience timeline or a new certification), follow the existing markup pattern for that section (`.tl-item` / `.cert`) rather than introducing new structures, and keep the resume data (roles, dates, certifications) accurate and internally consistent since this is a live CV.
