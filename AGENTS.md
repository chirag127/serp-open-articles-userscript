# serp-open-articles

Single-file userscript. It adds an "Open all article results (N)" button to
search-engine result pages (Google, Bing, DuckDuckGo, Brave Search,
Startpage, Kagi). On click it opens every article-type result in a new tab.

This repo is a child of the userscripts collection
(`chirag127/userscripts`, path `scripts/serp-open-articles`). It is
versioned on its own.

## Layout

- `serp-open-articles.user.js` - the whole script: metadata block, config,
  helpers, UI, bootstrap.
- `okf/` - knowledge bundle. Start at `okf/index.md`.
- `README.md` - user docs. `LICENSE` - MIT.

There is no `package.json`, no build step, no test suite and no CI.

## Commands

Syntax check (the only offline check):

```sh
node --check serp-open-articles.user.js
```

Healthy output: nothing printed, exit code 0.

Collection-level checks run from the parent `userscripts` repo:
`pnpm run validate` (metadata), `pnpm test`, `pnpm run lint`, and
`pnpm run build` (regenerates the catalog).

## Constraints

- Keep it one file with no dependencies and no build.
- Bump `@version` in the metadata block on every behavior change.
  `@updateURL` and `@downloadURL` point at `main` on
  `chirag127/serp-open-articles-userscript`.
- Keep the free features. Do not add paid services or API keys.
- Collection rule: no unsolicited floating panels on publisher pages; prefer
  the userscript manager menu or a shortcut. This script currently shows a
  fixed top-right button. Treat a change to that as a behavior change.
- Selectors in `SELECTORS` drift when engines re-skin. A count of `(0)` on a
  results page means a stale selector.
- Commit here and push first, then update the gitlink in the collection.
- Commit identity: the GitHub noreply address. The repo is public: no
  personal paths, work emails or secrets.

## Knowledge

See `okf/index.md` for architecture, commands and design decisions.
