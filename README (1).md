# Hijack × TCH R215K — Tiger Team Activity Board

Static dashboard (single self-contained `index.html`) served via [`serve`](https://www.npmjs.com/package/serve) on Railway.

## Deploy on Railway

1. Push this repo to GitHub.
2. In Railway: **New Project → Deploy from GitHub repo**, pick this repo.
3. Railway auto-detects Node (via `package.json`), runs `npm install` then `npm start`.
4. Once deployed, open the generated `*.up.railway.app` domain (or attach a custom domain under the service's **Settings → Networking**).

No environment variables or database are required — everything the page needs is inlined in `index.html` (fonts, data, styles).

## Updating the live numbers

The Metrics tab's north star and live-metrics strip are refreshed by re-running the Athena query pipeline and rebuilding `index.html` (see the `dashboard/` build scripts). After a refresh, replace this repo's `index.html` and push — Railway redeploys automatically on push to the connected branch.
