# mozeworks — GitHub Pages site

Live at **https://mozeworks.github.io/mw/**

## Deploy
Pushing to `main` publishes automatically (Settings → Pages → Deploy from branch → `main` / `root`).

The old site on Duda stays running at mozeworks.com; this repo intentionally has no `CNAME` file, so no custom domain is attached.

## Notes
- This is a single self-contained `index.html` — no build step, no dependencies to install.
- Fonts load from Google Fonts (Space Grotesk, Inter, JetBrains Mono) via CDN link in the `<head>`.
- Edit copy or colors directly in `index.html` — CSS variables at the top of the `<style>` block control the palette.
