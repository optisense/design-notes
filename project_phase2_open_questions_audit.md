---
name: project-phase2-open-questions-audit
description: "2026-10-22 audit of Collection Orchestration Phase 2 — what's genuinely still open beyond the entry-point deck's 2 cards, vs. already resolved, vs. tactical-not-strategic. 2026-10-27 AM: back-button-to-Project pattern resolved (Yordan liked it). 2026-10-27 10:15am (Ryan): PM sign-off on Projects integration FULLY RESOLVED — Yordan confirmed Projects is the AOI management layer, no changes needed; only save-timing (pre/post-checkout) still open. Dozen-AOI-persona question still fully open."
metadata: 
  node_type: memory
  type: project
  originSessionId: 4af29214-9245-414f-9677-ec607cad2f51
  modified: 2026-10-27T16:35:48.284Z
---

Jackson asked whether Phase 2 is "fully mapped" beyond the two open-question cards already built for [[project_ryan_entry_point_deliverable]] (upload-vs-drawing, multi-select/bulk-assign). Answer: no — three real gaps found, plus one likely-stale note.

**Genuinely open, not yet surfaced anywhere:**

1. **RESOLVED 2026-10-27** — "Use Analytic-style back for project context?" is answered in practice: Yordan reviewed the persistent-back-button-to-Project pattern in his 1:1 with Jackson and explicitly liked it, calling it out as something he hadn't envisioned. Not a formal written spec, but real PM endorsement of the pattern. See [[project_collection_orchestration]]'s 2026-10-27 round.

2. **FULLY RESOLVED 2026-10-27 (10:15am, Ryan/Jackson 1:1)** — Ryan relayed Yordan's direct confirmation: **Projects is the AOI management layer, no changes needed.** This is no longer a design-team assumption Jackson and Ryan are carrying alone — it's PM-confirmed. Still open, narrower than before: **when** an AOI/order gets saved to a Project (pre- vs. post-checkout) — Yordan leans post-checkout but hasn't committed either way, and the written PRD still doesn't mention Projects at all, so the *mechanics* of the handoff remain a conversation-level decision even though the *direction* is now settled. Full detail in [[project_collection_orchestration]].

3. **The dozen-AOI persona vs. real usage data, in tension.** Real order data shows almost all actual tasking is single-AOI or two-adjacent-AOI — in tension with Phase 2's PRD-stated ~dozen-AOI scope (justified by an NGA RCO "manage a dozen AOIs" persona). A sharper framing of this was already drafted for Yordan, but whether he's actually seen/answered it is unconfirmed in memory. Also worth separating: NATO/NGA RCO may actually be a *few-AOIs-but-frequent-revisit* persona, not a dozen-AOI-batch persona — a different product problem than what Phase 2 is currently scoped to solve. This is a strategic "are we solving the right problem" question, not a UI question — doesn't belong in the entry-point deck, needs a direct conversation with Yordan.

**Probably just stale, needs a one-line kill, not a real open question:**
- An old SAR/weather "unresolved" meeting note — the PRD already folds weather into feasibility scoring and treats SAR as a per-AOI-inherited Phase 1 choice. Worth a one-line confirmation with Yordan that this is dead rather than carrying it forward as live.

**Already resolved as design decisions — don't re-litigate:**
- Archive is out of scope for Phase 2 (Round 55) — this is presumably why the "archive" card was deleted from the deck.
- Upload auto-saves to both My Areas and the active tasking list (Round 66) — reflected in card 1 already.
- Bulk-manage checkboxes are toggle-gated, not persistent — matches the real shipped Bulk Delete My Areas pattern.

**Open but tactical, not strategic — belongs with Ryan on implementation, not in a Yordan-facing deck** (already logged in [[project_aoi_layers_bulk_manage_gap]], not duplicated here):
- Column-collapse order at narrow widths (which fields merge first).
- Drag-to-resize vs. horizontal-scroll-within-row for the AOI table at narrow widths.
- Row↔map sync direction (does selecting a row actually zoom/highlight the AOI, and vice versa).

**Adjacent, out of scope for Phase 2 specifically**: several unresolved Phase 1 items exist (resolution categories-vs-slider-default, "reliability" label copy, floating-panel-vs-footer placement, provider-identity-as-customer-facing-choice) — real open questions, but Phase 1-scoped, not part of this Phase 2 audit.

**How to apply**: items 1–3 are the real gaps in Phase 2's mapping. #1 is cheap to add to the existing entry-point deck whenever it's revisited. #2 and #3 are bigger and should go to Yordan directly, separate from the UI-options deck — don't fold strategic scope questions into a tactical entry-point comparison.

**Update 2026-10-27**: #1 and #2 got real movement in Yordan's 1:1 with Jackson the same morning — see [[project_collection_orchestration]]'s dedicated round for full detail. #3 (dozen-AOI persona vs. real usage data) was not discussed in that meeting and remains fully open.
