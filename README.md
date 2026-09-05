# Production AS

Placeholder site for Production AS. Static HTML and CSS, served from [Cloudflare Workers](https://developers.cloudflare.com/workers/static-assets/).

## Local preview

```bash
npm install
npm run dev
```

Open [http://127.0.0.1:43123](http://127.0.0.1:43123).

## Deploy

Log in to Cloudflare, then deploy:

```bash
npx wrangler login
npm run deploy
```

The Worker is named `production-as`. After deploy it is available on your `*.workers.dev` subdomain.

## Connect a custom domain later

1. Add the domain in the Cloudflare dashboard (or transfer DNS to Cloudflare).
2. Open **Workers & Pages** → **production-as** → **Settings** → **Domains & Routes**.
3. Choose **Add** → **Custom Domain** and enter the hostname.

You can also declare it in `wrangler.jsonc` and redeploy:

```jsonc
{
  "routes": [
    { "pattern": "example.com", "custom_domain": true }
  ]
}
```

Replace `example.com` with the real hostname before deploying.
