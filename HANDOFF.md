# HANDOFF - WAIS UAE Co-located

Last updated: 2026-12-16.

## Current state
- `index.html` is the imported 2,224-line landing page, unmodified. Fully self-contained (inline CSS/JS; only external deps are Google Fonts and Font Awesome 4.7 CDN).
- No local images yet; `assets/img` and `brand/` are empty placeholders.
- Not yet deployed; no repo remote or Cloudflare Pages project configured.

## Next steps
- Align with WAIS series styling/structure (header, footer, GTM `GTM-TXVM3FKK`, HubSpot forms portal `2953901`) as edits are requested.
- Add a real og:image and favicon.

## Deploy
- GitHub Pages via Actions (`.github/workflows/pages.yml`): push to `main` publishes. Set Settings > Pages > Source = GitHub Actions. Asset paths are relative (`assets/...`) for the project-site URL.
