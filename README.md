# baxendale.me

Personal portfolio/resume site for Alex Baxendale, published via GitHub Pages at [www.baxendale.me](https://www.baxendale.me).

The entire site is a single self-contained `index.html` — no build system, package manager, or framework. See [`CLAUDE.md`](./CLAUDE.md) for structure and conventions when editing.

## Local preview

Open `index.html` directly in a browser, or serve the repo root:

```sh
python3 -m http.server
```

## Deployment

GitHub Pages serves directly from the `main` branch root. Pushing to `main` deploys the site; there is no CI/build pipeline. `CNAME` configures the custom domain.
