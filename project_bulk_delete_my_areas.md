---
name: project-bulk-delete-my-areas
description: "Bulk-select-and-delete feature for the My Areas (saved AOIs) page — Figma file '🟢 Bulk Delete My Areas', per-card checkbox slide-in build; 9/30: now folded into Collection Orchestration's My Areas scope, open question on labeling/tagging vs. simple My-Orders-style naming"
metadata: 
  node_type: memory
  type: project
  originSessionId: 4cec16cf-8db8-4684-aec0-39e0002e3806
  modified: 2026-11-04T21:19:48.252Z
---

New project started 2026-08-31: adding bulk select-and-delete to the **My Areas** page (saved AOIs — Areas of Interest). Figma file **"🟢 Bulk Delete My Areas"** (fileKey `KipmW1ILejv1AkBvgG4HCs`), page/frame **"My Areas start"** (`170:1500`).

**Why:** Users need a way to select multiple saved areas at once and delete them in bulk, rather than one at a time.

## Structure
Left sidebar (`170:1591`) shows a scrollable list of 10 AOI cards (each `Background+Border` frame, 416×134 or 416×155, in a `List` container `170:1625`, `itemSpacing: 8`). Each card: pentagon icon, name, "Saved On" date + info icon, owner email, and a footer row with a full-width black "WATCH AOI" button + a 35×35 bordered square "Button menu - Show more" (hamburger icon) on the right.

Above the list is a **"Select Multiple AOIs"** row (`170:1971`, "Multi-select" frame) with a text label + `Forms/Switch` toggle — this row already had **hidden, unfinished pieces** for a completed multi-select state: a separator (`170:1976`, "/") and a **"Deselect All"** button (`170:1978`), both built but never wired up or made visible. There's also a hidden compound "select all + count" `Forms/Checkbox` instance (`170:1972`, label still reads placeholder "Checkbox Label") that was never finished either — left hidden, not needed for this pass since the row reads cleanly without it.

**Editing convention for this project:** built directly on the real frame Jackson linked (`170:1500`), in place — no sandbox/duplicate-first convention like the SFEC-3117 work ([[project_sfec3117_csv_bulk_invite]]). This file doesn't have an established WIP/sandbox page the way the Sub-Organizations file does, and the edit was small/contained, so direct-on-frame was the right call here. Worth checking with Jackson before assuming the same for larger changes in this file later.

## Checkbox slide-in — done (2026-08-31)
Per Jackson's request, each card's trailing hamburger-menu button slot now shows a centered checkbox instead, so users can bulk-select cards:
- Reused the exact same 35×35 bordered-square button container (`cornerRadius: 6`, 1px light-gray stroke, no fill) that the hamburger button already used — hid its icon (`SVG` child) and centered a real **`Forms/Checkbox Control`** instance (`Size=md, State=Unchecked, Color Theme=skyfi black`, componentKey `d084ad4bc8cb783544e5b8bb21b233a09dd6d986`) inside it (`x = y = (35-16)/2 = 9.5`).
- Applied identically to all 10 cards (`170:1626`, `170:1660`, `170:1694`, `170:1728`, `170:1762`, `170:1796`, `170:1830`, `170:1864`, `170:1898`, `170:1932`).
- Also turned the **"Select Multiple AOIs" switch ON** and revealed the previously-hidden **separator + "Deselect All"** button, since those pieces already existed in the file for exactly this state and completed the toolbar coherently without any overlap (verified — they sit in the same row, not stacked on the hidden select-all-checkbox element, which was left hidden).
- **Not yet built:** a way to actually *submit* the delete (no "Delete Selected (N)" action button exists yet — the ask so far was specifically the checkbox affordance; the bulk-delete action itself is a natural next step). Also unaddressed: what "Select All" (the hidden compound checkbox+label element) should say/do, and whether a selection count ("N selected") needs to appear anywhere — currently "Deselect All" has no count next to it.

## Dominic's refinement direction (2026-09-01 call)
Dominic had independently added a similar checkbox example to this same file the day before (unprompted overlap with Jackson's build — confirmed on the call it matches what Dominic had in mind). Feedback discussed:
- **Keep the checkbox** — Dominic considered a swipe-to-reveal-trashcan pattern (red box, single-item style) but felt that's more suited to single-item delete, not bulk. Checkbox stays as the mechanism.
- **Add a background fill behind the checkbox slot** so it reads more clearly as a clickable button attached to the card, not just floating negative space — using SkyFi's brand yellow (not red, since this isn't the swipe-delete pattern) rather than a plain white/bordered square. Jackson's framing: the fill adds noticeability/visibility, doesn't change the underlying checkbox mechanism.
- **Reuse that same background fill to indicate selected/active state**: a subdued/muted version of the fill by default, then the color "pops" (more saturated) once a card is actually checked — makes it visually unambiguous which cards are selected at a glance, without needing to inspect each checkbox individually.
- **Dominic is taking this one to finish himself** ("I can jam on that... call that one done") — he considers Bulk Delete My Areas the thing he wants pushed to development first, ahead of both new projects discussed same day ([[project_collection_orchestration]], [[project_atak_tak_plugin]]). Don't assume further work here is needed from Jackson's side unless Dominic circles back — check with him before building the yellow-fill/active-state refinement, since he may have already done it.

## Open next steps
1. Design the actual bulk-delete action (confirm dialog + trigger button — likely reuse patterns already proven in the SFEC-3117 work, e.g. destructive-confirm dialogs, see [[project_sfec3117_csv_bulk_invite]] / [[project_rbac_suborgs_figma]] for that muscle memory).
2. Decide what to do with the still-hidden "select all + count" checkbox element.
3. Consider whether checked cards need any visual state change themselves (e.g. highlighted border/background when selected) — not yet designed.

## Dominic's search/sort/filter draft — in progress (2026-09-16 design sync)
Separate follow-on ask from Asya: add **search, sort, and filter** to bulk AOI management. Dominic shared a first-draft screen; Ryan's reaction: "looks great," specifically praised moving the filter panel out of the header (where it felt cluttered) to sit **after/below it instead**, matching the existing pattern already used in **My Orders** — Dominic confirmed that was a deliberate emulation, per Asya's suggestion. Still needs: adding a **My Areas vs. Org Areas** filter toggle (matching the equivalent split already in My Orders) — Dominic flagged this himself as missing, not yet added. **Naming issue flagged by Ryan, not yet fixed:** the "Watched" / "Not watched" / "Auto" options in Dominic's draft read more like **filters** than they do whatever category Dominic currently has them under — Dominic agreed it needs real label work, was just placeholder to get something down. This is Dominic's own work, not Jackson's — noted here for context/continuity, not as a Jackson action item.

## My Areas now being drawn under the Collection Orchestration umbrella — open labeling question (2026-09-30 design sync)
Full meeting in [[project_design_sync_20260930]]. Dominic spent the afternoon continuing this page's design work, now explicitly framed as part of [[project_collection_orchestration]]'s "management of saved AOIs" scope (a ticket Asya drafted) rather than a standalone item — mine-vs-org sorting/filtering, and the watched/not-watched/auto-order-configured filters from the 2026-09-16 draft above, are being built out further.

**Central open question, Dominic's own framing:** is the labeling/tagging concept he's drawn **over-engineered**, or should "My Areas" instead follow the simpler flat-name pattern **My Orders** already uses (just a name, no tag taxonomy)? Whether these labels end up functioning as custom filters is the crux. Ryan's guidance: show it with that exact question attached at the critique, and separately ping **Mike** and/or **Asya** for the original intent behind wanting labels in the first place, rather than deciding unilaterally. Dominic can scale back to the My-Orders-style simple-name pattern if the answer comes back "overboard."

**Status:** targeting a "more ready state" by 2026-10-01 for the new weekly critique cadence's product-weekly review (see [[reference_skyfi_planning_cadence]]) — Dominic believes most of what Asya's ticket calls for is achievable same-day, aside from the labeling question. Sending Ryan screenshots for an async look in the meantime.

## Ryan took over and consolidated — near handoff-ready (2026-11-04 Design Sync)
With Dominic off the team ([[project_design_team_restructuring]]), Ryan picked up this file directly: pulled together all the open comment-thread feedback from the past week into one finished screen, same fileKey `KipmW1ILejv1AkBvgG4HCs`. Replaced the old org/my toggle + nonstandard buttons entirely with a **sort control + search filter** row, adopted the newer segmented control component. Treating this as **ready for engineering handoff** — intent is for Asya to sign off with no further design-side work needed, aside from what's flagged below.

**AOI lifecycle clarified for Jackson** (useful context, not new): saved → optionally **watched** (sends an email whenever new archive imagery matching the user's criteria enters, cadence configurable) → optionally **enable automatic ordering** (auto-purchases matching imagery on the saved card/payment method; nobody at SkyFi has actually turned this on yet). CTA reflects state: unwatched shows "Watch AOI," watched shows "Enable Automatic Ordering," automatic-ordering-on collapses to a status chip.

**Card component structure proposed, not yet built:** a shared wrapper (top section — name, saved-on date, owner, etc. — stays identical everywhere) with a **swappable footer subcomponent** per context (My Areas vs. Projects use different footers/actions), and potentially another wrapper layer on top for multi-select/select-all states. Rationale: the different card variants Jackson and Dominic each built separately for different surfaces are structurally the same thing minus the footer.

**Left open, explicitly out of scope for this pass:** whether clicking a row navigates directly (current My Areas behavior) vs. requires an explicit button (how Projects may want it, to avoid accidentally displacing someone's context) — flagged as a live open thread with Asya, not a regression to fix here. Multi-select interaction pattern itself is also being left as-is for this project; a bigger rework is possible once Collection Orchestration's multi-AOI flow and Projects' click-to-select converge, but that's a separate future pitch, not blocking this handoff.

**Minor cleanup still needed**: Dominic had already flagged mismatched icons and non-1:1 strings vs. the left nav on one of the screens in this file — still outstanding.

**How to apply:** treat this file as the current source of truth for My Areas sort/search/filter, superseding Dominic's 9/16 and 9/30 drafts referenced above. The only blocking unknowns are the card-footer-subcomponent build (not started) and Asya's eventual sign-off — everything else here is considered settled.
