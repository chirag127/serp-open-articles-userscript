---
type: Reference
description: Design decisions evident in the userscript source.
tags: [userscript, decisions]
generated:\n  by: claude-code\n  at: 2026-12-07
---

# Decisions

- Floating fixed button instead of injecting into the results column, so it survives layout changes (source comment).
- URL-based skip lists, not content inspection; hosts match exactly or by subdomain suffix.
- Dedupe by host + path so cached or AMP copies open once.
- Prefer `GM_openInTab` (background tab); fall back to `window.open` with `noopener,noreferrer`.
- Stagger opens with `setTimeout(0)` to reduce popup-blocker trips.
- Only `maxTabs` is user-configurable; the confirm threshold is a code constant.
