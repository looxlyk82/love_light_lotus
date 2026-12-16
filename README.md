# Love, Light & Lotus — Vercel deploy

A static site: no build step, no framework. Everything the app needs is in this folder.

| File | What it does |
|---|---|
| `index.html` | The whole app |
| `sw.js` | Offline support — the app opens with no Wi-Fi after the first visit |
| `manifest.webmanifest` + icons | Lets phones and tablets install it with the lotus icon |
| `vercel.json` | Stops the offline worker being cached, so updates reach people |

## Deploy with the Vercel CLI

```bash
npm i -g vercel
cd love-light-lotus
vercel          # first run: log in, accept the defaults → preview URL
vercel --prod   # publish to your production URL
```

When asked about settings, choose **Other** as the framework, leave the build command empty, and keep the output directory as the project root.

## Or deploy from GitHub

Push this folder to a GitHub repo, then in Vercel choose **Add New → Project**, import the repo, set the framework to **Other**, and deploy. Every push then updates the site.

## Updating later

Replace `index.html`, and bump the cache name at the top of `sw.js` (`lll-v2` → `lll-v3`) so installed copies pick up the change. People already using it will see a "New version ready" button.
