# whatsip.nl wiki

**whatsip.nl** is a tiny, very fast "what's my IP" site: no framework, no cookies, no trackers, no ads. Static HTML served from Cloudflare's edge, with a few edge functions for the dynamic bits. First visit is ~15 KB; Lighthouse mobile and desktop both score 100.

This wiki explains how everything works and how to host your own copy.

## Pages

| Page | What it covers |
|---|---|
| [[Architecture]] | How a request flows through Cloudflare Pages, the edge functions, and the static site |
| [[Self-Hosting]] | Step-by-step guide to running your own instance on Cloudflare Pages |
| [[Build-System-and-i18n]] | The zero-dependency build script, the flat URLs + client-side EN/NL switching, and how to add pages or languages |
| [[API]] | The public endpoints: `/ip`, `/api/info`, `/api/headers` |
| [[Testing-and-CI]] | The test suite and GitHub Actions workflows |

## Quick facts

- **Stack:** hand-written HTML/CSS/JS + a ~200-line Node build script. No framework, no runtime dependencies.
- **Hosting:** Cloudflare Pages (static CDN) + Pages Functions (edge TypeScript) — free tier covers millions of views.
- **Pages:** 11 total — one flat URL each (`/`, `/ipv6`, `/browser`, …), no redirects; language is switched client-side (EN/NL toggle), sitemap + self-referential canonicals.
- **Tools:** My IP, IPv6, Browser, Headers, WebRTC, Storage, Geolocation, Permissions — plus About, Privacy, and API docs.
- **Privacy:** the visitor's IP is read at the edge from a request header and never stored. No cookies, no analytics, no third-party requests at all (CSP is `self`-only).

## Local development

```bash
git clone https://github.com/StruisICT/whatsip.nl.git
cd whatsip.nl
npm install
npm run dev        # build + wrangler pages dev (local edge runtime on localhost)
npm run typecheck  # typecheck the edge functions
npm test           # full test suite (see Testing-and-CI)
```
