---
name: data-table-page-variant-review-20261222
description: "12/22 review of Ryan's Data Table changes (Page / Embedded / Embedded Mask variants) and the hidden Table Title layer; read-only, no edits made, reply to Ryan not yet sent"
metadata:
  node_type: memory
  type: project
  originSessionId: 8f48e921-9dbf-4e6d-bad0-f64351c76d1e
  modified: 2026-12-22T14:37:03.895Z
---

Ryan (12/21) reworked `Data Display/Data Table` (set `6011:7329`, Constellation file `Wp2S9zsRL4Xkc6l0G4oqjd`, page `227:736`). New `Type` variants: **Page** (fill, shadow, radius baked in, for full-page tables), **Embedded** (renamed from the old one, e.g. in Rowan), and experimental **Embedded Mask** (fade mask instead of gradient so it works on any background). Leading scroll is off by default in both embedded variants. Ryan is unsure whether Page needs a trailing fade. Related: [[project_data_table_graduation_20261207]], [[project_data_table_ryan_feedback_20261214]].

**Review findings (structure only, no screenshots, 12/22):**
- Ryan's comment asked about a hidden "Table Title" layer. It is `Header/Title`, a hidden TEXT layer in Embedded and Page only (not Mask), with no text style and no property reference. No instance shows it (only 2 instances of the set exist in the file). Recommendation: delete it.
- Page: fill bound to variable, 8px radius on all corners (variable-bound), clipping on, 2 drop shadows + 1 inner shadow. Shadow colors not checked for tokens.
- Page defines `Show Overflow Fade` and `Show Scroll Button` props but has no layers wired to them, so those toggles do nothing there. If a trailing fade is added to Page, use the Mask approach.
- Nit: fade layer names are very long; move the explanation into the description.

**Status:** no Constellation edits made (per [[feedback_ask_before_constellation_changes]]). Offered to draft a reply to Ryan; not sent or posted.
