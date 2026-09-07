# Self-Hosting

Everything you need to run your own copy of whatsip.nl on Cloudflare Pages. Total cost: **$0** for hosting (Cloudflare's free tier), plus your domain registration.

## Prerequisites

- A GitHub account (fork the repo)
- A free Cloudflare account
- A domain (optional — Pages gives you a free `*.pages.dev` URL that works out of the box)
- Node 22+ locally if you want to develop

## 1. Fork and personalize

Fork [StruisICT/whatsip.nl](https://github.com/StruisICT/whatsip.nl), then change the site identity:

- `scripts/build.mjs` — set `ORIGIN` to your domain (used for canonical URLs, the sitemap, and Schema.org markup); optionally change `BAKE` to pick which language is baked into the HTML / indexed.
- `src/strings.json` — all user-facing copy for both languages lives here; adjust branding text.
- `src/pages/ipv6.js` — replace `ipv4.whatsip.nl` / `ipv6.whatsip.nl` with your own probe hostnames (or leave them; the probe degrades gracefully if they don't resolve).
- Footer/copyright in `scripts/build.mjs` (`footer()` function).

## 2. Create the Cloudflare Pages project

1. Cloudflare dashboard → **Workers & Pages → Create → Pages → Connect to Git** → pick your fork.
2. Build settings:
   - **Build command:** `node scripts/build.mjs`
   - **Build output directory:** `dist`
3. Deploy. You now have `https://<project>.pages.dev` serving the full site, including the edge functions in `functions/` (Pages picks them up automatically — `wrangler.toml` just points at `dist`).

Every push to `main` deploys production; every PR gets its own preview URL.

## 3. Custom domain (optional)

1. Add your domain as a zone in Cloudflare and point your registrar's nameservers at it.
2. Pages project → **Custom domains** → add `yourdomain.tld`.
3. Add `www.yourdomain.tld` as a second custom domain — `src/static/_redirects` already 301s `www` to the apex (edit it to your domain).

## 4. IPv6 probe subdomains (optional)

The `/ipv6` capability check needs two single-stack hostnames:

- `ipv4.yourdomain.tld` — **A record only** (IPv4)
- `ipv6.yourdomain.tld` — **AAAA record only** (IPv6)

Caveat: Cloudflare-proxied records are dual-stack, which defeats the purpose. You need somewhere to point these that is genuinely single-stack (a small VPS, or DNS-only records to a host you control that serves HTTPS). If you skip this, the page still works — the probe just shows "unavailable".

## 5. Local development

```bash
npm install
npm run dev            # builds + runs wrangler pages dev on localhost (static + edge functions)
npm run typecheck      # tsc over the edge functions
npm run test:build     # validate the generated dist/
npm run test:links     # check internal links
```

`npm run manual-deploy` deploys from your machine with wrangler if you prefer not to connect Git.

## 6. Things you may want to strip

- `scripts/add-google-verification.mjs` — adds a Google Search Console TXT record via the Cloudflare API (expects a `CLOUDFLARE_API_TOKEN2` env var; never commit tokens).
- `scripts/monitor-performance.mjs` — pings production URLs (edit the hostnames or delete).
- `GOOGLE-SEARCH-CONSOLE.md`, `SEO-STRATEGY.md` — whatsip.nl-specific notes.

## What you do NOT need

- No database, no KV/R2 storage, no environment variables or secrets for the site itself.
- No paid plan — static hosting is unlimited on the free tier; the edge functions are free up to 100k requests/day.
- No separate API keys: everything dynamic comes from Cloudflare's own request metadata.
