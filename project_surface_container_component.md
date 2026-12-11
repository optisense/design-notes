---
name: project-surface-container-component
description: "2026-10-26: built ❖ Surface shared container (Header/Body/Footer, Shadow/Border elevation) in Staging after Ryan flagged modal/panel surface drift — Dialog/Cart/floating-panel migration still open"
metadata:
  node_type: memory
  type: project
  originSessionId: ff1b1f76-a33a-4a62-bbe9-19ad90390e65
  modified: 2026-10-27T13:07:22.318Z
---

Ryan commented on the Screen Archive file asking whether Modal and the floating overlay panel (and eventually the main left panel) should share one container component so colors/corner-radius stay in sync across WL/SIP themes. Verified this was a real, not hypothetical, problem before building anything — see [[feedback_ground_in_real_evidence]].

## Evidence gathered (three real Constellation surfaces compared)
- `Overlays/Dialog` (modal): bg `background/bg`, radius 6px (hardcoded), shadow via shared style `Light Mode Shadows/lg`, structure `ModalHeader`/`ModalBody`/`ModalFooter`.
- `Cart/Sidebar`: bg `background/bg.panel`, radius 8px (hardcoded), border only (no shadow), ad-hoc `Section`/`Divider` stack with the footer sitting *outside* the bordered shell.
- Pass Opportunity Settings floating panel (Screen Archive, `JEIDeLGcOeibHPtYAP1vaQ` node `235:3275`): shell bg hardcoded literal `white` (not even a variable), header/body/footer all `background/bg.subtle`, radius 12px (hardcoded), one-off custom shadow value.
Three different radii, three different bg tokens, two different elevation treatments, none bound to a reusable radius token (confirmed none exists in Constellation yet — `search_design_system` for "radius" returns empty).

## What was built
Per [[feedback_constellation_publish_workflow]]'s publish table, this is exploratory/touches-multiple-shipping-surfaces work → built in the **Staging** file (`DeV14owQKvNZY4rz0tRkCo`), Cards/Buttons page (`554:7911`), not directly in Constellation.

`❖ Surface` component set (node `1561:918`), two variants:
- **Elevation=Shadow** — fill `background/bg`, effect style `Light Mode Shadows/lg`, no stroke. For things that float free over a scrim (modals/dialogs).
- **Elevation=Border** — fill `background/bg panel`, stroke `border/border`, no shadow. For things that dock against persistent UI (side panels, floating overlay panels).

Both: fixed Header + scrollable Body (clipsContent, meant to be overridden to `layoutSizingVertical=FILL` with a fixed-height instance for tall panels) + fixed Footer, 8px corner radius (hardcoded placeholder — no token exists yet). `Header` and `Footer` are boolean component properties (`Header#1561:0`, `Footer#1561:3`), wired the same way the real `Overlays/Dialog` wires its `.closeButton`/`.footer` booleans. Verified all three visibility combinations work via test instances (removed after verification).

Component description on the set documents the rationale and the radius-token gap so it isn't lost on migration.

## Open next steps
- Heads-up to Ryan in #design-internal before moving further (per the publish-rules table).
- After approval: migrate `Overlays/Dialog`, `Cart/Sidebar`, and the Screen Archive floating panel onto `❖ Surface` in one coherent pass, not left half-done.
- Rebind the 8px radius once a real radius token ships (Spacing/Shape Confluence page is still proposed target-state, not live, per Ryan 2026-10-22).

How to apply: before building further on this, re-check whether Ryan responded in that comment thread — this was built from a research pass, not yet reviewed/approved.
