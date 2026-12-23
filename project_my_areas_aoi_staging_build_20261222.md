---
name: project-my-areas-aoi-staging-build-20261222
description: "12/22 My Areas (AOI) Staging build: AOI/Card plus List Header, Bulk Select Bar, Filters Panel; design file, open items, next steps"
metadata:
  node_type: memory
  type: project
  originSessionId: 8f48e921-9dbf-4e6d-bad0-f64351c76d1e
  modified: 2026-12-22T20:06:25.092Z
---

Design file for SFEC-2797 My Areas (search, sort, filter, bulk): fileKey `QpuWMlUAooFceWHwruCKBZ`, shipped states in section `95:1120` (11 frames), Round 02 card refresh `310:965` is not shipped and not worth building.

Built in Staging (`DeV14owQKvNZY4rz0tRkCo`, page "My Areas (AOI)"), unpublished, no Constellation changes:
- `AOI/Card` set `3001:1409` (Selection None/Unselected/Selected x Watch State Not Watched/Watching). Outline uses `border/border emphasized` for now (prod is darker). Thumbnail is a self-contained token-bound frame with the design's image, because the Thumbnail component set is NOT in Constellation.
- `AOI/List Header` `3013:1551` (Search Empty/Filled, boolean Filters Applied).
- `AOI/Bulk Select Bar` `3013:1733` (Mode Off/On x Selection None/Some).
- `AOI/Filters Panel` `3013:1969` (Scope Org Areas/My Areas, `Filters` slot).
- Last Staging checkpoint: version `2435904476964754844`. Old local `AOI card` set `1332:6436` is untouched, to be deprecated after the move.

**Why:** Jackson wants the My Areas screens rebuilt in Screen Archive from real components; net-new components need design-team sign-off then Ryan's approval before the cut-and-paste move to Constellation (Jackson already wrote Ryan a note about the card).

**How to apply / open items:**
- Next step: assemble the 11 states on the Screen Archive My Areas page as NEW frames (don't overwrite `1:2766` or `784:16407`).
- Auto Ordering card state blocked until the CTA label is confirmed on dev (browse read-only). Overflow menu item lists for Not Watched / Watching / Auto Ordering also need dev confirmation.
- Known gaps: Sort button label can't bold "Newest"; Delete link is plain red text (Button has no error theme, ask Ryan); Org Areas selected-segment icon renders pale; segment selected/unselected colors are my read of the design.
- QA to-fix list: empty-state icon should be Square AOI with Handles; badge inset top right; Sort menu width should match its button.
- Browser tab `2061263284` (app.skyfi.com/my-areas) is still open and should be closed.

See [[feedback_ask_before_constellation_changes]] and [[project_constellation_audit_20261222]].
