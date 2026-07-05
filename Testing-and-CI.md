# Testing & CI

## Test suite

`npm test` runs everything; each category also has its own script:

| Command | File | Checks |
|---|---|---|
| `npm run test:build` | `tests/build-validation.mjs` | `dist/` structure, all pages/assets present, sitemap URL count matches built pages, per-language i18n bundles, **no ad scripts** |
| `npm run test:html` | `tests/html-validation.mjs` | HTML validity (html-validate) |
| `npm run test:links` | `tests/link-checker.mjs` | Every internal link/asset reference in the built pages resolves (strips the `?v=` cache-buster) |
| `npm run test:api` | `tests/api-tests.mjs` | Live checks against the deployed endpoints: `/ip` returns a valid IP, `/api/info` shape, security headers, robots.txt |
| `npm run test:e2e` | `tests/e2e/site.spec.ts` | Playwright: pages load, IP displays, copy button, language/theme toggles, hreflang tags, no ad scripts |
| `npm run test:a11y` | `tests/accessibility.mjs` | axe-core accessibility audit |
| `npm run test:perf` | `tests/performance.mjs` | Lighthouse budget checks |
| `npm run test:visual` | Playwright `--project=visual` | Visual regression (baselines not committed yet) |

Build validation and the link checker are pure Node with no browser needed — they're the fast feedback loop when changing the build script or templates.

## GitHub Actions

- **`ci.yml`** — on every push/PR: `npm run build` + `npm run typecheck` (edge functions must compile). This is the merge gate.
- **`test.yml`** — on push/PR plus a nightly cron (02:00 UTC): the broader test categories, including live checks against production.

## Conventions

- The deployed site is the source of truth for `test:api` — those tests hit `https://whatsip.nl` (change `BASE_URL` if self-hosting).
- `strings.json` has a build-time parity guard: a key present in one language but not the other fails the build, so EN/NL can't drift.
- Performance regressions are treated as bugs: the site holds Lighthouse 100 on mobile, and the main risk is layout shift — pre-render placeholders for anything JS fills in later (see [[Architecture]]).
