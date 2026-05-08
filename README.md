# Diablo 4 Horadric Cube Reference

A single-page, GitHub Pages-ready reference site for quickly checking Horadric Cube recipe categories, material usage, and upgrade paths in a compact card format.

## What this project is

This is a static fan-made lookup page designed for speed:
- Sticky jump navigation
- Search across recipe cards
- Category filtering (Gear, Transmutation, Unique, Rune, Secret)
- Mobile-friendly Diablo-inspired theme

No build system, npm, or backend required.

## Local usage

1. Clone or download this repository.
2. Open `index.html` directly in your browser.

Optional local server methods:
- `python3 -m http.server 8000`
- Then open `http://localhost:8000`

## Deploy to GitHub Pages

This repo includes `.github/workflows/pages.yml` for automatic deployment.

1. Push this repo to GitHub.
2. Ensure your default branch is `main`.
3. In GitHub, go to **Settings → Pages**.
4. Under **Build and deployment**, choose **GitHub Actions** as the source.
5. Push to `main` (or re-run the workflow manually) to deploy.

## Content and source disclaimer

- This is an unofficial fan project and is not affiliated with Blizzard Entertainment.
- Recipe structure and category logic are inspired by the GameTruth Horadric Cube guide.
- Diablo IV names/assets belong to Blizzard Entertainment.
- Item data/tooltips/icon references may reference Wowhead where applicable.

## Future improvements

- Replace placeholder material icons with verified external Wowhead icon links.
- Add patch/season version badges per recipe.
- Add a lightweight printable mode.
- Add per-card verification tags tied to latest season testing.
