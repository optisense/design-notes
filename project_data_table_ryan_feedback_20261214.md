---
name: data-table-ryan-feedback-20261214
description: "Dec 14 2026 design sync decisions on Data Table + everything built in Constellation that day (unpublished), proposals pending Ryan, mock locations, open items"
metadata:
  node_type: memory
  type: project
  originSessionId: 75d2b1db-2d82-461f-8833-51fcd3271e62
  modified: 2026-12-15T14:57:14.212Z
---

**Decisions with Ryan (12/14 design sync):** column spacing stays on the row (Cells slot gap, 12 Mosaic / 16 CO) with an optional cell padding variable defaulting to 0; sizes scale monotonically (nothing bigger in a smaller size; Mosaic list view text may shrink); header gets no-fill + subtle fill; header gets a right/icon slot (sort icon in Projects, other icons in Users); stacked cells start as a vertical slot; numeric = right-aligned + mono; image cell = image fill at 100%; borders/zebra hidden by default; Ryan applied Hover/Selected props to all XS cells. Related: [[project_data_table_graduation_20261207]], [[project_table_primitive_build]].

**Built in Constellation 12/14 (in place, UNPUBLISHED; Jackson publishes and posts the #design-internal heads-up):** Cell set `5106:25` now 14 variants (7 types x M/XS), Row set `5092:42197`.
- `spacing/0` token (Primitives Tokens) bound to cell L/R padding on all variants.
- `Header Fill` boolean (bg muted) on Header cells; `Trailing` SLOT in Header cells (text now in wrapper `Header Content`, empty slot is 0.01px wide so header heights stay 40/34).
- New Type=Numeric (Mono/Regular/XSmall, right-aligned) and Type=Stacked (vertical Content slot, FILL/HUG, no clip, 2px gap, one default text line).
- Image cells: neutral 1x1 placeholder IMAGE fill at 100% (API cannot make a truly empty image fill); layer renamed Rectangle -> Image.
- XS text moved to 12px family: body/stacked Regular/2XSmall, numeric Mono/Regular/XSmall (heights Single 33->30, Multi 75->66, Stacked 37->34, Numeric 29). M unchanged (13px).
- Row Default only: `Divider` (border/border) and `Zebra` (bg subtle) booleans, off by default; Hover/Selected rows ignore them.
- Descriptions on Cell and Row updated (includes the "set the Cells slot gap" setup note).

**Proposals pending Ryan (not built):**
1. Double-border root cause: Hover/Selected rows draw top+bottom 1px highlight strokes INSIDE the row, Default rows draw divider at bottom, so any highlighted boundary stacks two lines. Proposed fix: remove inside top stroke, draw a 1px absolute line at y=-1 (pixel above the row). Heights unchanged; existing selected rows' top line moves up 1px; selected first row may clip if table clips. Cell-level Hover/Selected rects are a separate second highlight system (Ryan asked what they're for; keep/retire undecided).
2. Row fill: per-cell Header Fill leaves white notches across the row gap, so fill must be row-level. Jackson does NOT want a manual override or a toggle; recommended a `Fill` variant dropdown on Row (None/Subtle/Muted/Emphasized, 12 variants incl. Hover/Selected), replacing Zebra and the cell Header Fill. Alternative: a variable mode collection (hidden control). Token values Light/Dark: bg subtle #fafafa/#111111, bg muted #f4f4f5/#18181b.

**Mocks (plain frames, not components, left in Constellation Data and Analytics page below Table Components section):** root `5619:73` (border comparison current vs proposed, real cells/rows) and section `5623:273` (row fill options Light + Dark, Option A/B cards). Headers use row-level Muted fill; sort icons rebuilt with rescale. Jackson may ask to delete. Slack heads-up, Figma publish note, and a Figma annotation note for the mock were drafted in chat (not sent/placed).

**Open:** Ryan decision on Fill dropdown vs variable mode and on border fix; keep/retire per-cell hover rects; header fill contrast on dark/secondary surfaces unchecked; multi-line cells need vertical sizing Fill per instance (documented only); size L not built. After publish: scan Mosaic + CO for text overrides (Mosaic 208 cells Semibold/Small, CO 255 Component cells Regular/Small, 219 Medium/XSmall) and swap to 12px family, visually check frames; verify an existing Mosaic and CO header still shows its overridden text (header text moved into a wrapper); tell Chris Halverson Mosaic list text drops to 12px; tell Ryan about new `spacing/0` token. The 12/7 scan measured row.itemSpacing, not the Cells slot gap that actually separates cells.

**Gotchas learned:** `figma.createSlot` does not exist; clone an existing SLOT node and append it (stays SLOT), then set `componentPropertyReferences = {slotContentId: key}`; cloning a whole variant detaches it from the set (parent PAGE), turns its slot into a FRAME and drops Hover/Selected property refs, so `set.appendChild` and re-apply refs; `addComponentProperty(name,'SLOT','')` needs an empty-string default; empty HUG slots keep old width unless `resize(0.01,h)` first; component sets don't auto-resize after adding variants; `createAutoLayout` frames default to a white fill (clear it in dark mocks); screenshots can lag edits, re-render before trusting; icons must be `rescale`d not `resize`d (stroke 2 x size/24), and loop over `findAll` slots can hit empty slots, filter by label.
