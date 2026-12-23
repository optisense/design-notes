---
name: project-ryan-my-orders-comments-20261222
description: "Ryan's 12/22 build updates + comments on My Orders components in Constellation; Order Icon Archive teal-vs-gray question and live-app check"
metadata:
  node_type: memory
  type: project
  originSessionId: b6ff07be-51fe-4e38-a72e-1ee6af3270b8
  modified: 2026-12-22T20:11:14.270Z
---

On 12/22 Ryan left a batch of comments on the My Orders page (`879:129192`) of the Constellation Library (`Wp2S9zsRL4Xkc6l0G4oqjd`), after the components were graduated 12/11 (see [[project_my_orders_audit]]).

**Ryan's own build updates (no action needed):**
- `Orders/Order Card`: text props (Location, Name, Provider, Detail, Price), Show Preview/Show Link on Delivered variants only, Show Capture Attempt (off by default) + Capture Attempt text, order type/icon exposed on parent, status visibility boolean (status likely dropped for capture attempts).
- `Orders/Item Card/History Entry`: Title/Timestamp/Reason props, Show Timestamp, Icon swap, new Missed (orange) and Captured (green) kinds, sizes 14px title / 8px dot / 20px icon col, 12px timestamps (below prod's 10px but Constellation minimum), Cancelled to Canceled.
- `Orders/Item Card/Progress Step` + `Progress Section`: Label/Subtext props, Icon swap, Line Before/After exposed, tokens, Details slot + Show Details toggle (off by default), 187 layers renamed.
- `Orders/Order Header`: Order Status pill under total, Show Status toggle (on), discount off by default, header 96px.

**Order Icon thread (open as of 12/22):** Ryan asked why Archive was teal ("shouldn't it be gray?"), made Archive gray to match product and mocks, guessed teal = Mosaic (wrong: Mosaic is blue; teal was Archive). He also swapped all Insight tiles to yellow (matches prod). He changed Order Group from gold border/no shadow to match designs and prod. Jackson replied "I changed the colors because we discussed adding color to move away from gray, will double check my notes". That reply is still open.

**Live app check 12/22 (app.skyfi.com/orders):** Tasking = green `rgb(187,247,208)`, Archive/crop = gray `rgb(216,216,216)`, Insight = yellow `rgb(254,240,138)`. Prod gray is the `brand.muted` token, not a deliberate archive-is-gray choice, so the rebrand could move it.

**Notes history:** Archive was gray at first build (10/26). Teal was Jackson's pick 12/10-12/11, flagged as not in prod (needs a ticket for `orderItem.archive.bg` if kept). No note or transcript found of a specific Order Icon color decision with Ryan. Closest: 12/15 CX sync (AOI selected state, "more color than gray"), 12/16 sync (gray strokes invisible), 12/21 sync (rebrand leaning monochrome/white with tan accent).

**Suggested reply to Ryan (not sent, awaiting Jackson):** teal Archive was Jackson's 12/10 choice to add color but isn't in prod; fine with gray unless Archive gets a color in the rebrand, then a ticket for `orderItem.archive.bg`.

**How to apply:** don't re-derive the colors, start from this. Don't post the reply without Jackson's go-ahead.
