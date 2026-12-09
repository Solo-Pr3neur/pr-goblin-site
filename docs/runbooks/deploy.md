---
type: runbook
title: Deploy the site (draft)
updated: 2026-12-09
---
# Deploy the site (draft)

Stated from the README and `.github/workflows/pages.yml` only; review before relying on it.

## Preview locally
Open `public/index.html` in a browser. There is no build step.

## Deploy
1. Merge the change into `main` (the user merges pull requests). Every push to `main` runs the "Deploy site" workflow.
2. To redeploy without a change, run the workflow manually (`workflow_dispatch`).
3. Check: the workflow run succeeds and https://pr-goblin.anastasov.eu shows the change.
4. Rollback: revert the commit on `main` through a pull request; the push redeploys the previous content.

## Custom domain
Set by `public/CNAME` plus a DNS CNAME record `pr-goblin` pointing at the GitHub Pages host. Keep both in step.
