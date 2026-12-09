---
type: reference
title: Architecture (draft)
updated: 2026-12-09
---
# Architecture (draft)

Stated from the README and `.github/workflows/pages.yml` only; review before relying on it.

- The repo is the landing page for pr-goblin, served at https://pr-goblin.anastasov.eu.
- Everything served lives in `public/`: one static `index.html`, no build step.
- `public/CNAME` sets the custom domain; a DNS CNAME record `pr-goblin` points at the GitHub Pages host.
- Hosting is GitHub Pages. The workflow "Deploy site" runs on every push to `main` and on manual dispatch.
  It checks out, configures Pages, uploads `public/` as the Pages artifact and deploys it (`environment: github-pages`).
- Workflow permissions: `contents: read`, `pages: write`, `id-token: write`. Concurrency group `pages` cancels in-progress runs.
