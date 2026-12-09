# pr-goblin-site

The landing page for [pr-goblin](https://github.com/Solo-Pr3neur/pr-goblin), served at <https://pr-goblin.anastasov.eu>.

Everything served lives in `public/`: one static `index.html` with no build step. Every push to `main` deploys it to GitHub Pages (`.github/workflows/pages.yml`).

To preview locally, open `public/index.html` in a browser.

The custom domain is set by `public/CNAME` and a DNS CNAME record `pr-goblin` → `solo-pr3neur.github.io`.
