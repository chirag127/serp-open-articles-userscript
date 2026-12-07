---
type: Reference
description: Design decisions evident in the userscript source.
tags: [userscript, decisions]
generated:
  by: claude-code
  at: 2026-12-07
---

# Decisions

- Floating fixed button instead of injecting into the results column, so it survives layout changes (source comment).
- URL-based skip lists, not content inspection; hosts match exactly or by subdomain suffix.
- Dedupe first by exact href, then by host + path (`www.` stripped, trailing slash stripped, query and fragment ignored); AMP copies on another host or path are not merged.
- Prefer `GM_openInTab` (background tab); fall back to `window.open` with `noopener,noreferrer`.
- Stagger opens with `setTimeout(0)` to reduce popup-blocker trips.
- Only `maxTabs` is user-configurable; the confirm threshold is a code constant.
