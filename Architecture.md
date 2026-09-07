# Architecture

The whole site is designed around one idea: **answer at Cloudflare's edge, never touch an origin server.** There is no backend, no database, and nothing to scale.

```
visitor ──https──> Cloudflare edge
                     ├─ /             home page, static HTML from the CDN (instant, no redirect)
                     ├─ /ipv6 /browser /headers ...   static HTML from the CDN (instant)
                     ├─ /ip           plain-text IP, curl-friendly          (edge function)
                     ├─ /api/info     JSON: ip, ASN, geo, rDNS, TLS, ...    (edge function)
                     └─ /api/headers  JSON echo of request headers          (edge function)
```

## The static site

- 11 pre-rendered HTML pages live in `dist/` at **flat paths** (`/`, `/ipv6`, `/browser`, …), generated at deploy time by `scripts/build.mjs` (see [[Build-System-and-i18n]]).
- Each page is self-contained: critical layout in a shared `style.css`, page logic in a small inline script, and translations in a single client bundle `i18n.js`.
- **No language router and no redirects** (Sept 2026). Text is baked in English; a `#lang` toggle swaps the whole page to Dutch in place (client-side, persisted to `localStorage`, auto-detected from `navigator.language`). Google indexes the baked language per URL. Legacy `/en/*` and `/nl/*` URLs 301 to their flat path.

## The edge functions (`functions/`)

Cloudflare Pages Functions, written in TypeScript, typechecked in CI:

| File | Route | What it does |
|---|---|---|
| `functions/ip.ts` | `/ip` | Returns `CF-Connecting-IP` as plain text with CORS `*` |
| `functions/api/info.ts` | `/api/info` | JSON with IP, ASN/org, geo, timezone, TLS/HTTP protocol from Cloudflare's `request.cf` object, plus reverse DNS looked up via DNS-over-HTTPS |
| `functions/api/headers.ts` | `/api/headers` | Echoes request headers as JSON (cookies redacted) |

Everything dynamic comes from data Cloudflare already has at the edge (`CF-Connecting-IP` header, `request.cf` metadata) — no external services, no storage, `cache-control: no-store` on responses.

## How the home page avoids layout shift

The connection-details grid (ISP, location, reverse DNS, …) is pre-rendered in the static HTML with localized labels and `…` placeholders. `home.js` fills the values in place after fetching `/api/info`; unavailable values become `—` instead of removing the row. Nothing moves after first paint → CLS ≈ 0, which is what keeps the mobile Lighthouse score at 100.

## The IPv6 capability probe

`/ipv6` shows two things: which protocol you *used* to reach the site (from the edge), and whether your connection is IPv4/IPv6 *capable*. The capability probe fetches two hostnames — `ipv4.whatsip.nl` (A record only) and `ipv6.whatsip.nl` (AAAA record only) — and sees which succeed. If those single-stack hosts aren't set up, the probe degrades gracefully to "unavailable".

## Caching & headers (`src/static/_headers`)

- **HTML:** `max-age=0, must-revalidate` — always fresh after a deploy.
- **Versioned assets** (`style.css`, `app.js`, `i18n.js`): requested with `?v=<build timestamp>`, cached `max-age=31536000, immutable` — deploys bust the URL, so repeat visits are free.
- **Security:** self-only CSP (no third-party scripts/frames/connections), HSTS with preload, `X-Frame-Options: DENY`, restrictive `Permissions-Policy`.

## Offline support (`src/static/sw.js`)

A small service worker precaches the core pages and assets (network-first, cache fallback), so the browser-info and headers tools keep working offline. The precache fetches with `cache: 'reload'` so it never pins a stale HTTP-cached copy of the immutable assets.

## Honest-by-design

Some features were deliberately **not** built rather than built badly:

- **No speed test** — browser JS can't accurately measure fast lines (caps around 500–600 Mbps).
- **No DNS-leak test** — a real one needs an authoritative DNS server to observe the resolver; impossible from a static site.
- **No ads, no analytics** — nothing loads from any third party.
