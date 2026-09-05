# Production AS

Static HTML/CSS site for Production AS, served from [Cloudflare Workers](https://developers.cloudflare.com/workers/static-assets/).

Worker name in `wrangler.jsonc` is `production-as`. Cloudflare Builds requires that dashboard name to match.

## Local preview

```bash
npm install
npm run dev
```

Open [http://127.0.0.1:43123](http://127.0.0.1:43123).

## Deploy from GitHub

This repo is set up for [Workers Builds](https://developers.cloudflare.com/workers/ci-cd/builds/). After the code is on GitHub:

1. Open [Workers & Pages](https://dash.cloudflare.com/?to=/:account/workers-and-pages) in the Cloudflare dashboard.
2. **Create application** → **Import a repository**.
3. Authorize the **Cloudflare Workers and Pages** GitHub App if prompted, then pick this repository.
4. Leave **Build command** empty (there is no compile step).
5. Keep the deploy command as `npx wrangler deploy`.
6. Set the Worker name to `production-as`.
7. **Save and Deploy**.

Later pushes to `main` deploy automatically. Then attach your hostname under **Settings** → **Domains & Routes** → **Custom Domain**.

## Deploy from your machine (optional)

```bash
npx wrangler login
npm run deploy
```
