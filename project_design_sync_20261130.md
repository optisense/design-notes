---
name: project-design-sync-20261130
description: "11/30 Design Sync (Jackson/Ryan) — Mikkel's new mosaic overlap-exposure security objection, CO single-AOI-routing question posted to Jordan, point-based-tasking panel/footer never-coexist confirmed by Jordan, icon color rule ratified, table primitive validated live, Drive progress"
metadata:
  node_type: memory
  type: project
  originSessionId: 6b0ecb9b-28e8-4e16-a5bb-119037b4f5cb
  modified: 2026-11-30T21:23:36.216Z
---

Design Sync 2026-11-30 (Granola id `85bb0f98-8064-4ef4-9a28-c8332868a1d0`), 1pm MST. Attendees: Jackson, Ryan only. Read via full transcript (not just the AI summary) since several decisions and open questions only surfaced in the back-and-forth.

This is a high-level index — full detail for each topic was written into the relevant topic-specific memory file, linked below. Don't duplicate content here; update the linked files directly when this topic resumes.

## Mosaicing — see [[project_mosaic_ordering_prd]]
- Overlap threshold still not firmed up by Jordan/Ozzy.
- **New, more serious objection from Mikkel** (relayed by Ryan, not raised directly to Jackson): don't expose an overlap number/meter to customers at all — security/gaming risk (bad actors probing for change-detection pairs or signaling analyst interest). Proposes a generic "can't fulfill, too much overlap" message instead.
- Real UI decisions: card's per-item Add-to-Cart button disables (not repurposed) in mosaic/select mode to keep price visible; corner target (~40×40) stays the expand/collapse toggle; card-body click means select only in mosaic mode. **Ryan wants this posted to product-internal for sign-off before building**, since it changes the live default Archive card.
- Other Mikkel feedback: strong preference for List view (floated as mosaic's *default* view), drop "add as separate images" from the mosaic flow entirely, and a real open question about whether the UI's implied image-layering order can even be honored by the processing pipeline (pipeline reportedly has no layering concept).
- Plan: bring the overlap-exposure question to Thursday's wider-team critique (Asya, Mikkel, Mike).

## Collection Orchestration — see [[project_collection_orchestration]]
- **Blocking question Ryan posted to Jordan in Product-Internal, unresolved**: does single-AOI tasking route through CO at all, or stay a separate simple flow? Both Asya and Mikkel have told Ryan independently that single-AOI should stay simple/streamlined.
- Reviewed Jackson's 5 entry-point concepts for adding a 2nd AOI live — Ryan's real-time top pick was the underlined link+icon (Option 2), though he liked the whole "obvious target" family; doesn't fully match Jackson's own pre-sync favorite (Option 4, AOI-count-preserved + button) — not reconciled.
- Transition-helper concepts (toast+undo / one-time coachmark / proactive tooltip) all liked; Ryan suggested stacking the toast + tooltip rather than picking just one.
- New sequential multi-AOI resolution flow shown (resolve one → "Add to Cart, Continue" → next one, or "Add All") — Ryan liked it, wants it socialized to the wider team.
- User-facing naming for this mode ("multi-AOI mode" / "Collection Orchestration" / unnamed action copy) still undecided.
- Combined single-toggle cart-footer button tried and rejected by both as more confusing than 2 separate buttons; price-vs-"Add All" placement still unresolved.
- Ryan's fresh-eyes critique of the dual-expand-panel mockup: too much duplication between the 2 chevrons/2 close buttons, and too many simultaneous red/orange warnings with no clear priority — still real, unresolved.
- Next big initiative after this: pass selection.

## Point-Based Tasking — see [[project_point_based_tasking]]
- **Jordan confirmed**: the point-based-tasking floating panel and the CO-phase-1 footer/panel will never be open at the same time — Tasking Revamp is a bridge; those components eventually fold into CO's own footer-expander pattern.
- Ryan's visual direction: make the point-based-tasking footer/panel look more integrated into the footer itself, matching Dom's CO-phase-1 footer-expander style, not the current more-separated look.
- Down-arrow-flips-to-up (expands in place) vs. right-arrow-flips-to-close (expands to a floating panel/drill-in/page) convention confirmed as a real reusable rule.

## Design System — see [[reference_design_system_icons]]
- **Ratified**: icon and label should be the same color when the icon represents the same concept as its label (e.g. inside a button); chevrons/indicator-only elements stay muted with a hover-darken state. Brand-color icon accents deferred to post-rebrand.
- Chevron/arrow icon sizing is still genuinely undefined (16 vs 20px seen with no rule) — Jackson owes a real per-context size table for the spacing/sizing wiki page. Not done yet.
- Daniel's Chakra dark-mode exploration assessed by Ryan as low-priority, low-contrast, and oddly more broken today than last week (cause not investigated) — not a current priority.

## Table Component (Constellation) — see [[project_table_primitive_build]]
- Ryan reviewed the real Staging primitive live, strongly validated the "one universal table, skinned per surface" architecture (matches his own stated best-case scenario from 11/23).
- Real, still-open bug reconfirmed: raw "◇" component-symbol characters still visible in table cell/column layer names — Jackson thought these were gone, they're not.
- Ryan's own next step: build the real Projects table himself using these primitives as a stress test; separately needs to reconcile with something called "Wood" (unclear context, clarify next time).

## Drive / Projects Lite (Ryan's own projects) — see [[project_skyfi_drive_asset_preview]]
- Drive fleshed out substantially: empty state, hover/select states, sticky filter/search bar, right-click context menu mirroring the multi-select toolbar, multi-select "least common denominator" action-disabling rule, in-progress interactive mini-map (Asya's push).
- Real minor bug: Drive's date formatting is an unswapped Resin leftover, hard to read — needs fixing before ship.
- Projects Lite PRD already out and firming up; Drive's own PRD not yet sent by Asya but firming up behind the scenes.
- Next design sync: cover Projects (Workspace Projects, [[reference_workspace_projects_design]]) together — ran out of time this session.

## Action items
- **Jackson**: post the mosaic card-interaction change to product-internal before building it; confirm whether "add as separate images" is a hard mosaic requirement; ask engineering what the image pipeline actually does with overlapping/layered scenes; bring the overlap-exposure question to Thursday's critique.
- **Jackson**: update point-based-tasking mocks assuming the panel/footer never coexist with CO's; restyle the footer/panel to match Dom's CO-phase-1 pattern; write up the confirmed rollout functionality.
- **Jackson**: define and document chevron/arrow sizing per context (buttons, accordions, etc.); strip the lingering "◇" characters from table cell/column layer names.
- **Jackson**: socialize the CO sequential multi-AOI flow and entry-point options with the wider team once Jordan answers the single-AOI-routing question.
- **Ryan**: get Jordan's answer on single-AOI routing (posted pre-sync); build the Projects table from the primitive; continue Drive buildout; cover Projects together next sync.

## How to apply
The single biggest open thread from this sync is Jordan's still-pending answer on whether single-AOI tasking routes through Collection Orchestration — that answer reframes how much of today's CO entry-point work even applies to the default flow, so don't present that work to the wider team as settled until it lands. The mosaic overlap-exposure question (numeric meter vs. generic rejection message) is the other live, unresolved, security-flavored question headed to Thursday's critique — don't assume either direction without checking back.

**Addendum (added 2026-12-07)**: in this sync Ryan also floated making both cart-footer buttons outlines and labeling them "Apply" ("Apply to (1) AOI" / "Apply to All"); he called it tentative and suggested getting feedback from others. Jackson adopted it on 12/7 for all multi-AOI screens. See [[project_co_footer_header_rollout_20261207]].
