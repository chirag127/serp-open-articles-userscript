> Maintained in [chirag127/serp-open-articles-userscript](https://github.com/chirag127/serp-open-articles-userscript). [Install](https://raw.githubusercontent.com/chirag127/serp-open-articles-userscript/main/serp-open-articles.user.js) · [Catalog](https://chirag127.github.io/userscripts/)

# serp-open-articles

Userscript that adds a **"Open all article results (N)"** button to search-engine results pages and, on click, opens every article-type result in a new tab.

## Supported engines

- Google (`www.google.com/search`)
- Bing (`www.bing.com/search`)
- DuckDuckGo (`duckduckgo.com`)
- Brave Search (`search.brave.com/search`)
- Startpage (`www.startpage.com/do/search`)
- Kagi (`kagi.com/search`)

## What it skips

URL-pattern filter, hostname-suffix matched:

- **Video** — youtube.com, youtu.be, vimeo.com, dailymotion.com, twitch.tv
- **Social** — twitter.com, x.com, facebook.com, instagram.com, tiktok.com, linkedin.com, pinterest.com, pinterest.co.uk, threads.net
- **Shopping** — amazon.com, amazon.in, amazon.co.uk, amazon.de, ebay.com, etsy.com, walmart.com, flipkart.com, aliexpress.com
- **Maps / official tools** — maps.google.com, and the `/maps` path on google.com and bing.com
- **Image-only** — imgur.com, flickr.com

PDFs pass through (`.pdf` URLs are usually articles).

The script also drops exact-duplicate hrefs, then de-duplicates by host + path (`www.` stripped from the host, trailing slash stripped, query string and `#fragment` ignored) so variants of the same URL open once; AMP copies on a different host or path are not merged, and it unwraps Google's `/url?q=` and DuckDuckGo's `/l/?uddg=` redirector links before filtering.

## Install

1. Install [Tampermonkey](https://www.tampermonkey.net/) (or Violentmonkey / ScriptCat).
2. Click → **[install](https://raw.githubusercontent.com/chirag127/serp-open-articles-userscript/main/serp-open-articles.user.js)**

## Use

1. Run a search on any supported engine.
2. A floating button appears top-right: **Open all article results (N)**.
3. Click it.
4. If 5 or more tabs would open, a `confirm()` dialog asks first.

## Settings

| Key | Default | Meaning |
|---|---|---|
| `maxTabs` | `10` | Hard cap on the number of tabs opened per click. |

Change it in Tampermonkey's value editor (script > Storage). `GM_setValue` exists only inside the userscript sandbox, so typing it in the page's devtools console throws `ReferenceError`; the only other option is adding a line such as `GM_setValue('maxTabs', 20)` to the script itself.

The confirm-threshold is hardcoded at 5 in the source — edit `CONFIRM_THRESHOLD` near the top of the script if you want different.

## Test

There is no build step and no test suite. A cheap offline syntax check:

```sh
node --check serp-open-articles.user.js
```

It prints nothing and exits 0 when the file parses.

## Project layout

- `serp-open-articles.user.js` - the whole userscript (metadata block, config, helpers, UI, bootstrap).
- `okf/` - repository knowledge bundle (start at `okf/index.md`).
- `LICENSE` - MIT.

## Known limitations

- **Selectors drift.** Search engines re-skin their result pages every few months. If the count reads `(0)` on a SERP that clearly has results, the selector in `SELECTORS` for that host needs updating. The code has a `h2 a[href], h3 a[href]` fallback for hostnames with no `SELECTORS` key, but every `@match` host has a key, so the fallback never runs on a supported page; a stale selector just shows `(0)`.
- **Brave Search** uses `:has()` — works in modern Chromium and Firefox 121+. In a browser without `:has()` the whole selector list is invalid, `querySelectorAll` throws, and no button renders.
- **Popup blocker** can trip when opening many tabs from a single user gesture. The script prefers Tampermonkey's `GM_openInTab` and falls back to `window.open`, and staggers opens with `setTimeout(0)`. If it still trips, allow popups for the engine in your browser settings.
- **Engine-internal links** (e.g. Google's `/search?q=related:...`) are filtered out by matching the result URL's hostname against the current page's hostname.
- **Infinite scroll / instant-results** — a MutationObserver on `document.body` re-runs the count at most once per 400 ms (a throttle: the first mutation schedules a run, later ones are ignored until it fires). Because `renderButton()` rewrites the button's `textContent` inside the observed subtree, each render causes another mutation, so the count keeps re-running about every 400 ms even when the page is idle.

## License

MIT.

[![Install](https://img.shields.io/badge/install-userscript-blue)](https://raw.githubusercontent.com/chirag127/serp-open-articles-userscript/main/serp-open-articles.user.js)
