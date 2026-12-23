---
name: project-aoi-card-icon-watcher-fix-20261223
description: "12/23 AOI/Card (Staging 3001:1409) fixes for Ryan's feedback: info icon stroke, new Watcher Count; Screen Archive update pending"
metadata:
  node_type: memory
  type: project
  originSessionId: 4d083eaa-9575-4bdc-aa5b-0435c4510a29
  modified: 2026-12-23T16:34:27.069Z
---

Ryan (thread 2056589290 in Staging `DeV14owQKvNZY4rz0tRkCo`): info icons broken, watcher count missing on bottom row. Cause: info icon was Lucide 24px (2px stroke) resized to 14px so the stroke stayed heavy; the earlier build had no watcher count at all and never compared against the live page.

Fixed in Staging (Jackson published): stroke 1.5 on info icon and new bell in all 6 variants; added `Watcher Count` frame (bell + number) left of the CTA with props `Show Watcher Count` (BOOLEAN) and `Watcher Count` (TEXT, default "1"). Prod shows count whenever others watch (seen on a card still showing "Watch AOI"). Gotcha: a boolean property has ONE set-wide value, so per-variant visibility is impossible; it is on in all variants.

Pending: as of the last check the Screen Archive file (`JEIDeLGcOeibHPtYAP1vaQ`, page "🟡 My Areas (AOI)", 27 AOI/Card instances in 10 frames) had NOT accepted the library update. Plan once accepted: leave count on in frames 2.4 and 3.2 (Watching), set Show Watcher Count off in the other 8 frames.

**How to apply:** re-check instances for a `Show Watcher Count` property before running cleanup. Live My Areas URL is `/saved-aoi` (not /my-areas). Reply to Ryan's thread not yet posted.
