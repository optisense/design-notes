---
name: my-areas-screen-archive-build-20261222
description: 12/22 My Areas (AOI) states assembled as new frames in Screen Archive from published Staging AOI components; gaps left
metadata:
  node_type: memory
  type: project
  originSessionId: b6ff07be-51fe-4e38-a72e-1ee6af3270b8
  modified: 2026-12-22T20:51:22.440Z
---

Screen Archive (JEIDeLGcOeibHPtYAP1vaQ) page "🟡 My Areas (AOI)": 10 NEW frames "My Areas · <state> (prod 12/22)" at x=0, y=2720 + 1400*n. Old frames 1:2766 and 784:16407 untouched.
Built from the Staging AOI sets (Card, List Header, Bulk Select Bar, Filters Panel), which Jackson published 12/22, plus Constellation Overlays/Menu, Menu/Group, Menu/Item, Feedback/Empty State, Feedback/Skeleton.
States: With Areas, Search Filter, Filters Applied (Watching), Bulk Mode, Filters Panel x2 (My/Org), Sort Menu, Card Menu (Not Watched), No Areas Found, Loading.

**Update (design file QpuWMlUAooFceWHwruCKBZ node 95:1120 is the source of truth):** added Card Menu Watching + Auto Ordering frames, menu icons now match design (bell, settings, satellite, earth, download, pencil, copy, trash; Delete neutral), zero state = No Areas Found with '0 items' and Square AOI icon. Menus use Ryan's new Overlays/Menu.

**Remaining gaps (old list, partly resolved):** zero state (no prod copy captured); Watching and Auto Ordering card menus (need account with watched area; CTA label unconfirmed); header says "42 items" and side nav still shows FREE badge (inherited from cloned shell); Bulk "Delete" has no (N) count; Empty State icon is a bell, skeleton is generic blocks; Delete link style needs Ryan.

**Why:** Jackson wants Screen Archive to match prod. **How to apply:** don't overwrite old frames; keep building as new frames.

**Organized 12/22:** frames renamed and grouped into 3 sections at x=2400 on the My Areas page: "1 · List states" (931:27424), "2 · Sort, filter and select" (931:27425), "3 · Card menus" (931:27426). Header counts set per state; FREE badge hidden (not deleted) in each frame's side nav, so unhide if prod still shows it. Legacy frames (1:2766, 784:16407, section 4:1160) untouched at their old spots.

**Correction 12/22:** prod shows a PRO badge in the side nav for Jackson's account, not FREE. The FREE badge hidden on all My Areas frames should be unhidden and changed to PRO.
