# Pocketly Website Blood

A Blood-language recreation of the [Pocketly landing site](https://pocketly.is-a.dev/) — the showcase for Pocketly, a free shopping and budgeting app with 13 practical money tools.

The page is **rendered, served, and built by Blood** (0.0.28), not a checked-in HTML file. The visual design, stylesheet, fonts, logo, and interactions are kept faithful to the original site.

Live site: **https://19sh0190-ux.github.io/pocketly-website-blood/**

## How Blood is used

- `src/content.blood` — all marketing copy, links, stats, tools, and the comparison table as typed Blood data.
- `src/site_top.blood`, `src/site_middle.blood`, `src/site_bottom.blood` — Blood functions that render each section, including the hero, 13 tool cards (looping over `tools()`), privacy bento grid, download cards, and developer quick-start.
- `src/site.blood` — `render_page()`, the single source of truth for the HTML document.
- `src/main.blood` — CLI, an `http.App` layer (`SiteApp`) that serves the page and every static asset from memory, and the static-site builder (`build`).
- `src/site_tests.blood`, `src/server_tests.blood` — 15 tests covering the rendered content, the in-memory HTTP server, and the on-disk build.
- `assets/` — untouched Pocketly static assets (`styles.css`, `script.js`, `icon.svg`, `fonts/`), loaded by the server and copied into `dist/` by the builder.
- `dist/` — the generated GitHub Pages site, rebuilt from Blood on every push.

## Requirements

- [Blood](https://github.com/anomalyco/blood/releases) `0.0.28`

## Run locally

From the repository root (so `assets/` can be found):

```sh
blood run . -- --port 8124
# open http://127.0.0.1:8124/
```

Or build a standalone binary and use the CLI:

```sh
blood build -o pocketly-website-blood
./pocketly-website-blood                       # serve on http://127.0.0.1:8124/
./pocketly-website-blood --port 9000           # serve on another port
./pocketly-website-blood build dist            # render the static site into dist/
./pocketly-website-blood help
```

### Routes

| Route | Response |
| --- | --- |
| `/`, `/index.html` | Rendered landing page (`text/html; charset=utf-8`, `Cache-Control: no-cache`) |
| `/styles.css`, `/script.js` | Static assets (`public, max-age=300`) |
| `/icon.svg`, `/favicon.ico` | Pocketly logo (`image/svg+xml`) |
| `/fonts/inter-latin-variable.woff2`, `/fonts/plus-jakarta-sans-latin-variable.woff2` | Fonts (immutable cache) |
| `/healthz` | `ok` |
| `/robots.txt`, `/sitemap.xml` | Generated from Blood |
| anything else | Styled 404 page |

## Verify

```sh
blood pkg fetch
blood check
blood test
blood build -o pocketly-website-blood
./pocketly-website-blood build dist
```

## Project layout

```text
package.blood              Blood manifest (deps: http, html)
package.lock               Locked dependencies
src/
  content.blood            Copy, links, tools, stats, comparison rows
  site_top.blood           Head, header, hero, stats strip
  site_middle.blood        What is Pocketly, platforms, 13 tools, why Pocketly
  site_bottom.blood        Download, quick-start, footer, robots/sitemap/404
  site.blood               render_page() assembler
  main.blood               CLI, HTTP app layer, asset cache, static builder
  site_tests.blood         Content tests
  server_tests.blood       HTTP + build tests
assets/                    Original Pocketly CSS, JS, SVG and fonts
dist/                      Generated GitHub Pages output
.github/workflows/pages.yml  Blood check/test/build, then deploy dist/ to Pages
```

## Deploy

`.github/workflows/pages.yml` installs Blood `0.0.28`, fetches the locked packages, runs `blood check` and `blood test`, builds the site into `dist/`, verifies that the committed `dist/` matches the fresh build, and deploys it to GitHub Pages on every push to `main`.

## Credits

- Original site: [19sh0190-ux/pocketly-website](https://github.com/19sh0190-ux/pocketly-website) (design, copy, CSS, JS, logo, and fonts).
- App: [Pocketly web app](https://app.pocketly.is-a.dev/) · [Pocketly for Android](https://github.com/19sh0190-ux/pocketly-android) · [Pocketly AI](https://ai.pocketly.is-a.dev/).
- Fonts: Inter and Plus Jakarta Sans under the SIL Open Font License (licenses are kept in `assets/fonts/`).
- Built with [Blood](https://github.com/anomalyco/blood).

Prices and offers are entered by you. Pocketly does not check live listings or merchant terms, and its results are estimates for learning — not financial advice.
