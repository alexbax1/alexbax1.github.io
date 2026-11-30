# baxendale.me

Personal site for Alex Baxendale, published via GitHub Pages at [www.baxendale.me](https://www.baxendale.me): a profile page at `/`, personal projects at `/playground/`, and small browser games at `/games/`.

Every page is a single self-contained HTML file — no build system, package manager, or framework. See [`CLAUDE.md`](./CLAUDE.md) for structure and conventions when editing.

## Local preview

Open `index.html` directly in a browser, or serve the repo root:

```sh
python3 -m http.server
```

## Deployment

GitHub Pages serves directly from the `main` branch root. Pushing to `main` deploys the site; there is no CI/build pipeline. `CNAME` configures the custom domain.
