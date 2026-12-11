---
name: feedback-favicon-theme-contrast-diagnosis
description: "Diagnostic habit: when a hosted icon/logo is reported as 'disappearing' or 'invisible', check light-mode vs dark-mode screenshots before assuming an export/file-format bug"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 775f764f-08e2-4ab9-9068-f925aeb58678
  modified: 2026-09-25T15:24:14.293Z
---

When a partner/host app reports a SkyFi icon or favicon "breaking" or becoming invisible, the fastest diagnosis is comparing screenshots of the same icon in the host's light mode vs. dark mode — not immediately assuming a PNG export, transparency, or file-format bug.

**Why:** on [[project_robinhood_collab_favicon]], the first instinct (both Jackson's framing and Claude's initial response) was to suspect a PNG/alpha-transparency export issue. Asking for a dark-mode screenshot alongside the light-mode one immediately showed the real cause: a single static asset was being reused across both themes, so it had good contrast in one and blended invisibly into the other. No export bug existed at all — the fix is theme-aware asset swapping, not a different export.

How to apply: next time a hosted logo/icon/favicon is reported as broken or invisible, ask for (or take) screenshots of it in both light and dark host contexts before proposing an export-format fix. If it reads fine in one theme and vanishes in the other, the fix is theme-aware asset swapping (see [[project_arcadia_army_sip]] for the implementation pattern SkyFi already has), not a new export.
