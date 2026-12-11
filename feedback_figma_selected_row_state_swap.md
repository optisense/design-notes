---
name: feedback-figma-selected-row-state-swap
description: "When swapping which row/item represents 'selected' in a mockup, a row's layer name does not follow a text relabel, and a selected-state indicator can be encoded across multiple independently-bound properties (fill + stroke) that must be moved together"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 2026-11-23-co-step-through
  modified: 2026-11-24T14:54:10.861Z
---

Hit repeatedly while building a 5-screen step-through concept in [[project_collection_orchestration]] (2026-11-23), where which AOI was "selected" in a table needed to move between two rows (e.g. Hoboken ↔ DUMBO) across different screens.

**Gotcha 1 — a row's layer name does not follow a displayed-text rename.** When two rows swap which real-world item they represent (renaming the visible AOI name text from "Hoboken" to "DUMBO" on one row and vice versa on the other, to avoid a duplicate name), the row *frame's own layer name* (e.g. `Row — Hoboken`) stays whatever it was originally — it has no relationship to the text content inside it after a rename. Looking up `screen.findOne(n => n.name === "Row — Hoboken")` later will reliably find the wrong row once a swap has happened. This caused a real placement bug: an "In Cart" badge was added to the row literally named `Row — Hoboken` on the assumption that meant "the row currently displaying Hoboken," when by that point it was displaying the other AOI's name.
**Fix**: after any such swap, always resolve "the Hoboken row" by its *currently displayed text* (`row.findOne(n => n.type === "TEXT" && n.characters === "Hoboken")`), never by layer name — and re-verify this on every subsequent screen built from that one, since clones inherit the stale layer name too.

**Gotcha 2 — a "selected row" visual state can be split across two independently-bound properties that don't move together automatically.** In this table, a selected row = peach `fill` (bound to one variable) **and** amber top+bottom `stroke` (bound to a separate variable) — ground-truthed by inspecting an untouched, correctly-selected row. Reassigning which row is "selected" by only changing `fills` (which is what the obvious `row.fills = [...]` edit does) leaves `strokes` completely untouched — the amber border stays physically on the *old* row, and the newly-selected row is left with its old plain divider stroke. The result looks like a row is bordered/"selected" that isn't, and the real selected row is missing its border — exactly the kind of thing that reads as a stray visual bug rather than an obvious logic error, since both rows still render *something* plausible-looking.
**Fix**: when moving a "selected" indicator between rows, treat fill and stroke (and any other state-bound property — check for more than just the one you first notice) as one unit. Audit by comparing every row's actual bound-variable ids for both `fills` and `strokes` against its checkbox/selected state programmatically (not just eyeballing a screenshot) before calling a multi-screen set done — a one-line `grep`-style check across all rows in all screens caught two silently-wrong screens here that a visual skim had already passed.

**How to apply generally**: in any Figma mockup where an "identity" (name) and a "state" (selected/highlighted) both live on reusable row/card components, and either gets reassigned between instances, don't trust the component's own internal naming as a stable identifier — resolve by the property that actually matters (displayed text for identity, the full set of state-bound visual properties for selection) — and do a full programmatic audit across every affected screen before finishing, not just the one or two that look obviously right.
