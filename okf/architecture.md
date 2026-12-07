---
type: Architecture
description: Structure and data flow of serp-open-articles.user.js.
tags: [userscript, architecture]
generated:
  by: claude-code
  at: 2026-12-07
---

# Architecture

One file: `serp-open-articles.user.js`, wrapped in an IIFE.

- Metadata block: matches Google, Bing, DuckDuckGo, Brave, Startpage, Kagi. Grants `GM_openInTab`, `GM_setValue`, `GM_getValue`. Runs at `document-end`.
- Config: `DEFAULT_MAX_TABS = 10`, `CONFIRM_THRESHOLD = 5`, `SKIP_HOSTS`, `SKIP_PATH_PREFIXES`, per-engine `SELECTORS`.
- `collectResults()`: picks a selector by hostname (fallback `h2 a[href], h3 a[href]`), unwraps Google `/url` and DuckDuckGo `/l/?uddg=` links, drops exact-duplicate hrefs, then drops via `isSkippedUrl` unparseable URLs, non-http(s) URLs, `SKIP_HOSTS` matches (exact or subdomain suffix) and `SKIP_PATH_PREFIXES` matches (host + path prefix), then same-host links, and dedupes by `www.`-stripped host + path (trailing slash stripped, query and fragment ignored). The fallback selector is unreachable on `@match` hosts, since each has a `SELECTORS` key.
- `openAll()`: caps at `maxTabs` (from `GM_getValue`), confirms when count >= 5, opens tabs one per `setTimeout(0)` tick via `GM_openInTab` or `window.open`.
- `boot()`: waits for `document.body`, renders a fixed top-right button, and re-renders through a MutationObserver throttled to one run per 400 ms (not a debounce: the timer is never reset). The render rewrites the button's `textContent` inside the observed `document.body`, which triggers another mutation, so it re-runs about every 400 ms even on an idle page.
