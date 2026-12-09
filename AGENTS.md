# pr-goblin-site: static landing page for pr-goblin. Docs map: [docs/README.md](docs/README.md)

## Rules
- Everything served lives in `public/` (one static `index.html`, no build step). Keep `public/CNAME` intact: it sets the custom domain.
- Only pushes to `main` deploy (GitHub Pages, `.github/workflows/pages.yml`); `staging` does not deploy.

## Verify
- None (static site): open `public/index.html` in a browser.

## Gotchas
- The site deploys only from `public/`; files outside it are never served.
