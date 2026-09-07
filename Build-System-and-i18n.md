# Build system & i18n

The entire build is one dependency-free Node script: `scripts/build.mjs`. It turns `src/` into a fully static `dist/` in well under a second.

## Source layout

```
src/
  strings.json        single source of ALL copy, keyed per language: { "en": {...}, "nl": {...} }
  pages/
    home.html         per-page content fragment (no <head>, no nav — just the main content)
    home.js           that page's client script (inlined into the built page)
    browser.html / browser.js
    ...
  static/
    style.css  app.js  sw.js  _headers  _redirects  robots.txt  manifest.json  favicon.svg
scripts/build.mjs     the generator
functions/            Cloudflare Pages Functions (TypeScript, not touched by the build)
```

## What the build does

For each entry in the `PAGES` array in `build.mjs` (one flat page each — **no per-language loop**):

1. Wraps the page fragment in the shared shell: `<head>` (title, meta description, self-referential canonical, OpenGraph/Twitter cards, Schema.org JSON-LD, theme bootstrap), nav bar, footer. The text is baked in the default language (`BAKE = "en"`); `<html>` carries `data-i18n-title`/`data-i18n-desc` so the client can swap `<title>`/meta on toggle.
2. Replaces `{{base}}` with `/`, and each `{{t:key}}` with `<span data-i18n="key">…</span>` (baked English text) so the client can swap it in place. Nav/footer labels get `data-i18n` spans; the theme/lang buttons get `data-i18n-aria`.
3. Inlines the page's `.js` file at the end of `<body>`.
4. Writes flat `dist/<page>.html` (e.g. `dist/ipv6.html`).

It also emits:

- `i18n.js` — one bundle with the **full NL/EN dictionary**, `window.t(key)` for client scripts, and the in-place language swap: on load it picks a language (`localStorage.lang` → `navigator.language`) and, on `#lang` click, rewrites every `[data-i18n]`/`[data-i18n-aria]` element plus `<html lang>`, `<title>` and the meta description — no reload.
- `sitemap.xml` — one flat URL per page with `lastmod` (no hreflang alternates).
- Copies of everything in `src/static/`.

Asset URLs get a `?v=<build timestamp>` query so they can be cached immutable for a year while every deploy busts the cache.

The `PAGES` array is also the **nav order**: entries with a `nav` key appear as tabs, in array order.

## URLs & language (flat, client-side — Sept 2026)

Every page has **one flat URL** (`/`, `/browser`, `/ipv6`, …) and is served directly — there is no `Accept-Language` router and no per-visit redirect. Language is switched **client-side**: English is baked into the HTML and the `#lang` toggle swaps the whole page to Dutch in place (persisted to `localStorage`, auto-detected from `navigator.language`). Trade-off: Google indexes the baked language (EN) per URL. Legacy `/en/*` and `/nl/*` URLs 301 to their flat path via `src/static/_redirects`. The previous `/en//nl/` design is recorded (superseded) in `docs/localized-urls.md`.

## Adding a page

1. Create `src/pages/mypage.html` (content fragment) and optionally `src/pages/mypage.js`.
2. Add its strings to **both** languages in `src/strings.json` (a parity check fails the build if a key exists in one language only).
3. Add an entry to `PAGES` in `scripts/build.mjs` — give it a `nav` key if it should be a tab.
4. `node scripts/build.mjs && node tests/build-validation.mjs`.

## Adding a language

1. Add a top-level language object to `strings.json` with every key translated (the parity check requires all languages share the same keys).
2. Add the language code to `LANGS` in `scripts/build.mjs` (and, if it should be the indexed one, set `BAKE`). The full dictionary ships in `i18n.js`, so the new language is available via the toggle immediately.
3. Extend the `#lang` toggle in `clientI18n()` if you want to cycle through more than two languages (today it flips EN↔NL).

## Performance rules baked into the design

- No render-blocking third parties (there are no third parties at all).
- Translations and scripts load `defer`; the theme is applied by a tiny inline script before paint (no flash).
- Anything filled by JavaScript after load is **pre-rendered with placeholders** in the static HTML so nothing shifts (CLS ≈ 0). If you add a dynamic element, reserve its space.
