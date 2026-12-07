---
type: Architecture
description: Structure and data flow of serp-open-articles.user.js.
tags: [userscript, architecture]
generated:\n  by: claude-code\n  at: 2026-12-07
---

# Architecture

One file: `serp-open-articles.user.js`, wrapped in an IIFE.

- Metadata block: matches Google, Bing, DuckDuckGo, Brave, Startpage, Kagi. Grants `GM_openInTab`, `GM_setValue`, `GM_getValue`. Runs at `document-end`.
- Config: `DEFAULT_MAX_TABS = 10`, `CONFIRM_THRESHOLD = 5`, `SKIP_HOSTS`, `SKIP_PATH_PREFIXES`, per-engine `SELECTORS`.
- `collectResults()`: picks a selector by hostname (fallback `h2 a[href], h3 a[href]`), unwraps Google `/url` and DuckDuckGo `/l/?uddg=` links, drops skipped hosts and same-host links, dedupes by host + path.
- `openAll()`: caps at `maxTabs` (from `GM_getValue`), confirms when count >= 5, opens tabs one per `setTimeout(0)` tick via `GM_openInTab` or `window.open`.
- `boot()`: waits for `document.body`, renders a fixed top-right button, and re-renders through a MutationObserver debounced to 400 ms.
