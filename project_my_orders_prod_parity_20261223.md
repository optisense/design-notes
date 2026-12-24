---
name: my-orders-prod-parity-20261223
description: "12/23 Screen Archive My Orders: 7 prod-parity frames (Order Details = modal over map) + 9 proposed Domino's/mosaic frames; gaps and open items listed"
metadata:
  node_type: memory
  type: project
  originSessionId: c9373467-48a4-4b0a-a7d1-f584fa23a7f4
  modified: 2026-12-23T19:10:47.383Z
---

Screen Archive (JEIDeLGcOeibHPtYAP1vaQ) page "🟡 My Orders" (24:943): section "Prod parity · 12/23" (972:27427) at x=2400, 7 frames built from live app.skyfi.com/orders on 12/23 (Jackson's account). Original frame 24:944 untouched.
Frames: 1.1 Order list (967:11729), 1.2 Sort menu (967:16418), 1.3 Filter drawer (972:16362) + 1.4 scrolled (972:26556), Order Details 2.1 archive (998:14682), 2.2 multi-item (998:15365), 2.3 recurring (998:15902).

**Order Details layout (Jackson corrected twice):** list stays docked left; Order Details is a MODAL PANEL over the map ("Order Details Panel", absolute, x=551 y=26, 934x1144, radius lg, appended LAST so it renders above the map). Gray header band (bg subtle), name strip indented, card 12px margins on gray body. Spacing/radius bound to Constellation tokens 12/23.

**Recurrence block gotcha:** the 2.3 Staging `Orders/Order Card/Recurrence` instance kept a stale Navigation alignment override that reset on click-in. Fixed by editing the Staging component (Navigation = space-between, 0 left padding, all 3 variants), publishing, then REPLACING the instance with a fresh one (overrides can't be removed via API, only values written). Library update only reached the Screen Archive after a second publish/accept.

**Proposed section (not live in prod)** `1017:15647` at x=2400 y=6100: 9 frames cloned from 2.2, built from Domino's Tracker Round 02 content: P1.1-P1.4 (no schedule / planned / in progress / captured+history), P2.1-P2.4 (missed / attempt 2 planned closed + open / captured on attempt 3), P3.1 mosaic order details (library `Orders/Item Card/Mosaic`, image rows collapsed, placeholder order SKYFI-2612MSC1, data is library default). Uses library Capture Attempt (3884da16...), History Entry (ff4d738f...), Progress Section Details/History slots. Expanded mosaic added: P3.2 `1032:20632` (both image rows expanded, top of modal) and P3.3 `1032:21529` (same, scrolled to bottom, body absolute under pinned header); expanded rows show library placeholder data (both 60 km², 7 cm vs 50 cm in the collapsed line). Not built from Domino's: 9 edge-case excerpts, anatomy board, mobile board.

**Gaps / flagged:** list subtitle renders uppercase; prod labels progress section "Order History" (prod frames follow prod; proposed frames use Library "Item Progress"); recurrence link "Cancel Recurrence" vs component "Delete Recurring Order"; thumbnails are default imagery; org list trimmed to 10; Likelihood row flag-gated; filter drawer composed ad hoc; map is satellite (prod light street); Cancelled/Refunded/Capture Failed/insight states not built (not seen live).

**Open:** Ryan's 12/23 comment on 2.2 ("extra bg I saw in the library update"). Root cause confirmed read-only: Constellation (file Wp2S9zsRL4Xkc6l0G4oqjd, page My Orders) `Orders/Item Card/Progress Section` master `6005:2720` has a solid `background/bg` fill on its Steps slot `6005:2724` (Details/History slots have none), painting over the Item Card's `background/bg panel`; not an override, every instance inherits it. NO change made (Constellation edit needs Jackson's OK, [[feedback_ask_before_constellation_changes]]). Proposed fix: remove the Steps slot fill, leave unpublished for Ryan; unchecked whether it hides the progress line. Jackson is tagging Ryan himself with the link (node-id=6005-2724); no reply posted. Mosaic details are unverified against live prod.

**Why:** Jackson said Domino's Tracker page covers only Satellogic windowed tasking and is missing prod screens, then asked to also build the mosaic version and the new Domino's ones. **How to apply:** see [[project_my_orders_audit]], [[feedback_only_build_whats_in_prod]] (proposed frames kept in a separate labeled section for this reason), [[project_mosaic_cart_card_readiness]]; Domino's file itself was not edited.
