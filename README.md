# Torque & Tech — By Vijay Dangwal

A public blog documenting technological developments in the auto industry:
diagnostics & AI, emissions & regulation, electrification, autonomy,
software-defined vehicles, powertrain, and fleets.

Views are the author's own and do not represent his employer.
No employer-confidential information is published here; articles are built
from public sources, cited in each post.

## Site

Single-file static site: `index.html` (articles, categories, search,
timeline archive, about page — no build step, no dependencies).

## Publishing on GitHub Pages

1. Create a **public** repository named `torque-tech` under the `VjDang`
   account (empty — no README, .gitignore, or license), and add it to the
   Muse GitHub App installation selection so Remy can push to it.
   - Alternative for a root URL (`https://vjdang.github.io/`): name the
     repository `VjDang.github.io` instead.
2. Push `index.html`, `README.md`, and `.nojekyll` to the `main` branch.
3. In the repository: **Settings → Pages → Build and deployment →
   Source: Deploy from a branch → Branch: `main` / (root) → Save.**
4. The site goes live at:
   - `https://vjdang.github.io/Torque-Tech/` (repo `torque-tech`), or
   - `https://vjdang.github.io/` (repo `VjDang.github.io`).
5. Optional later: custom domain under Settings → Pages → Custom domain,
   with DNS records at the registrar.

## Adding an article

Add an entry to the `POSTS` array in `index.html` (slug, title, category,
date, tags, excerpt, body paragraphs, sources), commit, and push.
GitHub Pages redeploys automatically.
