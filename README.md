# MWI Coffee

A small, dependency-free static site for **MWI Coffee** — a fictional single-origin
coffee roaster used as a Cloudflare Pages demo.

No build step. Just static `index.html` + `styles.css` + SVG assets, so it works
with **both** ways of shipping to Cloudflare Pages:

- **Cloudflare Drop** (drag-and-drop Direct Upload) — zip this folder and drop it in the dashboard.
- **Pages + Git integration** — connect this repo; every `git push` auto-deploys.

## Local preview

```sh
open index.html
```

## Deploy: Drag-and-drop ("Drop")

1. Dashboard → **Workers & Pages** → **Create application** → **Pages** → **Drag and drop your files**
2. Name the project `mwi-coffee`
3. Drop the folder (or `mwi-coffee.zip`) → **Deploy site**
4. Live at `https://mwi-coffee.pages.dev`

## Deploy: Git integration

1. Dashboard → **Workers & Pages** → **Create application** → **Pages** → **Connect to Git**
2. Pick `mattyboi92/mwi-coffee`, framework preset **None**, build output `/`
3. Every push to `main` redeploys automatically.
