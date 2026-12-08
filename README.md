# Toyota Urban Cruiser Hyryder Strong Hybrid — Digital Twin

Interactive client-side dashboard for 23EEE361, Team T16.

## Live dashboard
This repository is configured for GitHub Pages. After enabling Pages from **Settings → Pages → Deploy from a branch → main → /(root)**, the dashboard is served from `index.html`.

## Contents
- `index.html` — self-contained dashboard; no build step required for GitHub Pages.
- `source/` — editable React + TypeScript/Vite source project and data.

## Run the source project locally
From the `source` directory:

```bash
npm install
npm run dev
```

For the source build, run `npm run build`. The root `index.html` is the prebuilt single-file dashboard for static hosting.
