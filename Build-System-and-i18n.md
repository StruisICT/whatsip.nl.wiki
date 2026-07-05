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

For each entry in the `PAGES` array in `build.mjs` × each language:

1. Wraps the page fragment in the shared shell: `<head>` (title, meta description, canonical, `hreflang` alternates, OpenGraph/Twitter cards, Schema.org JSON-LD, theme bootstrap), nav bar, footer.
2. Replaces `{{t:key}}` placeholders with the language's string from `strings.json`, and `{{base}}` with `/en/` or `/nl/`.
3. Inlines the page's `.js` file at the end of `<body>`.
4. Writes `dist/en/<page>.html` and `dist/nl/<page>.html`.

It also emits:

- `i18n.en.js` / `i18n.nl.js` — per-language runtime bundles exposing `window.t(key)` for client scripts (a page only downloads its own language, ~half the payload).
- `sitemap.xml` — all pages × languages with `hreflang` and `lastmod`.
- Copies of everything in `src/static/`.

Asset URLs get a `?v=<build timestamp>` query so they can be cached immutable for a year while every deploy busts the cache.

The `PAGES` array is also the **nav order**: entries with a `nav` key appear as tabs, in array order.

## Localized URLs

Each language gets real, indexable URLs (`/en/browser`, `/nl/browser`) rather than client-side language swapping — that's what lets Google rank both languages. The root `/` is a cookieless edge function that 302s on `Accept-Language`. The language toggle in the top bar links to the sibling URL of the current page. Design notes: `docs/localized-urls.md` in the repo.

## Adding a page

1. Create `src/pages/mypage.html` (content fragment) and optionally `src/pages/mypage.js`.
2. Add its strings to **both** languages in `src/strings.json` (a parity check fails the build if a key exists in one language only).
3. Add an entry to `PAGES` in `scripts/build.mjs` — give it a `nav` key if it should be a tab.
4. `node scripts/build.mjs && node tests/build-validation.mjs`.

## Adding a language

1. Add a top-level language object to `strings.json` with every key translated.
2. Add the language code to the `LANGS` handling in `scripts/build.mjs` and to the router in `functions/index.ts`.
3. The build emits the new `/xx/` tree, `i18n.xx.js`, and sitemap entries automatically from there.

## Performance rules baked into the design

- No render-blocking third parties (there are no third parties at all).
- Translations and scripts load `defer`; the theme is applied by a tiny inline script before paint (no flash).
- Anything filled by JavaScript after load is **pre-rendered with placeholders** in the static HTML so nothing shifts (CLS ≈ 0). If you add a dynamic element, reserve its space.
