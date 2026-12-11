---
name: project-provider-selection-pattern
description: "Dominic's provider-selection design exploration (Phase 1 Optical Tasking Revamp) — standardizing provider selection so it doesn't need to be rebuilt for Collection Orchestration; Jackson's up-chevron/expanding-footer idea adopted; naming now 'system-selected provider' (not 'expected'/'recommended'); three override flows + advanced-options placement open as of 2026-10-13"
metadata: 
  node_type: memory
  type: project
  originSessionId: 0c44ad4c-207a-4d22-8624-1f3c7f65d3d4
  modified: 2026-10-14T16:24:58.870Z
---

Surfaced 2026-10-05 Design Sync. Dominic is exploring how to standardize **provider selection/display** across two efforts that currently handle it differently: the Phase 1 Optical Tasking Revamp (where it lives as an "expected provider" accordion inside the Resolution section) and the emerging **Collection Orchestration** "SkyFi recommendation" concept ([[project_collection_orchestration]]). Trigger: Angel posted in #dev-commercial asking about the mechanics of the current expected-provider selection, and Dominic used it as the opening to force a standardization conversation before engineering builds the pattern twice and has to rip one out later.

**Why this matters as a design-process point, not just this one feature**: Dominic frames this explicitly as the kind of forward-looking, anticipatory design thinking designers should be doing more of — catching "this will collide with an upcoming feature" before dev builds something that has to be redone. Worth remembering as a model for flagging similar collisions elsewhere.

## Two design explorations shown
Both move provider selection **out of Advanced Options** into its own first-class section, specifically to stop the floating tasking panel from covering so much of the map (a complaint Angel and others have raised).

1. **Exploration 1 — new expandable section inside the tasking sidebar.** Pulls the provider dropdown out of Advanced Options into its own collapsible section (styled off Ryan's existing Tasking Revamp radio-selection pattern), with the system-recommended provider (e.g. "Vantor 30m") visually separated from the rest of the sortable/filterable option list. Two header-style variants explored: a plain "Provider" label, vs. a more informative header that previews the currently-expected provider even while the section is collapsed (so changing other criteria doesn't force a re-expand just to see what changed) — matching the existing "Image Preferences" collapsed-preview pattern, though Ryan flagged that pattern is itself "old legacy" (vertical-bar styling) and due for a refresh to a cleaner 1- or 2-line format.
2. **Exploration 2 — provider surfaced in the sticky pricing/Add-to-Cart footer**, closer to the current floating-panel approach, just repositioned. Jackson's read: this one is already closer to where Collection Orchestration is heading conceptually (system-recommended option vs. weighing alternatives), so it's the stronger pick specifically *because* it won't need to be reworked later — **"I think design exploration 2 is better because it's already leading into what we're trying to accomplish."** Dominic's caveat: the Collection Orchestration version of this would drop the current likelihood-of-capture/feasibility-score frame shown here (an oversight to hide on a future pass, not a deliberate inclusion).

## Jackson's idea, well received: up-chevron card instead of a floating panel
Rather than a separate floating panel for the expanded provider view, make the footer element an up-chevron that expands a **card sliding up directly within the tasking sidebar** (reusing the same real card/button componentry already built for this), showing the expected provider + details in place. Dominic liked it and floated extending it with a **swipe left/right gesture** to flip between different priority views (speed / reliability / resolution / price) within that same expanded card, rather than needing multiple separate sections.

## Scope agreed without much debate
**Provider and max cloud cover should both come out of Advanced Options** — both Ryan and Dominic agree these are intuitive-enough, frequently-relevant settings that don't belong "hidden in the junk drawer." Incidence angle and azimuth, by contrast, genuinely belong in Advanced Options since they require real domain education to use correctly.

## Ryan's recurring strategic question, not resolved
Ryan keeps returning to: should the tasking flow **branch at the very first step** — provider-first vs. SkyFi-auto-recommend vs. specific-pass-at-a-time vs. recurrence-setup — rather than cramming all of that into one nested, increasingly tangled flow? Raised again here as a standing open question, not a decision.

## Real UX edge cases flagged, none resolved yet
- If filtering narrows results down to a single possible provider, does the provider section still need to show/expand at all?
- Multiple competing primary actions on screen at once once this section is open — Ryan counted "4 black buttons" plus the header control all competing for attention; unclear if clicking one clears/conflicts with another.
- Card-style treatment inconsistency: "capture opportunities" and "past selection" cards currently look different from each other with no explained reason.
- How does a user get back to "just use the system/automatic selection" after manually picking a provider? Ryan's existing Tasking Revamp work had this as an explicit sidebar toggle/button; not yet decided whether this new pattern needs the same.

## Real signal Ryan is pulling in: Argus query on manual vs. automatic provider selection
Ryan queried Argus for how many users today manually select a provider vs. just accept SkyFi's automatic choice. Early read skews more toward manual selection than either of them expected, but Dominic suspects this is skewed by **SAR tasking**, which inherently requires picking a provider (unlike optical) — Ryan plans to re-query a few more ways before treating it as a real signal. Dominic's prior expectation, informed by talking to Jordan: "we expect and want the SkyFi recommendation to be what's selected most of the time" — i.e., automatic/recommended should dominate. Worth checking back on this once Ryan has cleaner numbers before citing either way.

## Decision: keep the happy path fast, don't let this become a wizard
Dominic floated (then walked back himself) a more drastic restructure: set phenomenology/dates/resolution, no Advanced Options, no provider — and "Add to Cart" becomes "Next," moving into a dedicated provider-selection step. Both Ryan and Dominic agreed against this: it would blow up the current "3 clicks and you're done" quick-add flow into something that feels like a multi-step wizard, which they explicitly want to avoid for the happy path (power users opening nested tabs can see more complexity, but the first thing a new user sees / what gets demoed should stay simple).

## How to apply
This connects directly to [[project_collection_orchestration]] (the "SkyFi recommendation" concept is the same underlying pattern) and to [[project_point_based_tasking]] (Ryan's point-vs-shape framing from the same sync touches the same "how do we structure the tasking flow's branching" question). Dominic explicitly invited help: "if you want to jump in on some of this recommendation work, I'd love an extra set of hands" — this is open for Jackson to pick up, not just observe.

## Design Sync update, 2026-10-07: three explorations shown, option 3 (expanding footer panel) preferred
Dominic brought three concrete design explorations to this sync — provider as its own stack section, footer-based, and an **expanding footer panel**. Group preference landed on the third, which is the real built-out version of Jackson's up-chevron-card idea above (slides up within the sidebar rather than a separate floating panel) — confirms that idea was the right call, now with real build detail: the expanding panel needs a scrim behind it and should stop short of full height (75–80%) so the collapse control stays reachable, and should behave consistent with existing tab-expand behavior already in the product.

**"Recommended" terminology debate, leaning toward a change**: Jordan's original intent was that "Recommended" implies a calculated, expert SkyFi recommendation based on user inputs. Ryan's concern: since the provider is already pre-selected by the time the user sees it, "recommended" reads as past-tense/redundant — and the system is non-deterministic 2–3% of the time anyway (routing can change). **Suggested replacement: "expected provider"** — more accurate given the pre-selection + occasional routing variance. If a user overrides the system's pick, the SkyFi stamp/label should be removed entirely (not left showing a contradicted recommendation). Not yet finalized, but this is the first real convergence on wording since the term was left open in this memory's earlier entries.

**New, real gap flagged**: the recommendation is currently **static** (computed once from form inputs), not dynamic against stated priorities (speed, resolution, reliability) — a real future improvement, not yet scoped.

**"Assured Tasking" flagged for removal** — it's a Planet-specific product term, not a SkyFi term, and is causing internal confusion where it's used. Treat as a renaming cleanup item wherever it appears in tasking copy.

**Action items**: Ryan to share the provider-recommendation and point-based-tasking explorations with CS for review in about a week and a half (shifted slightly since next Monday is a holiday — cadence moves to Tuesday/Thursday that week). Dominic to rename the design exploration files consistently so the preferred option 3 (expanding footer) is clearly labeled, not just "exploration 3."

**How to apply**: treat "expanding footer panel" (Jackson's up-chevron idea) as the converging direction, not just one of three options anymore — next design pass should build this out further rather than keep exploring all three. Start using "expected provider" in new copy/mockups going forward unless told otherwise; flag any remaining "Assured Tasking" or "Recommended" labels found elsewhere as cleanup debt.

## Tasking revamp design sync, 2026-10-13 (Jackson, Yordan, Dominic) — "expected provider" reversed, three override flows scoped
Granola meeting `ecd115ca-42fa-40a9-a6f9-2bfae3de6d42`. **Supersedes the 2026-10-07 naming decision directly above** — only six days later, "expected provider" is now itself flagged as the problem: it implies a promise the system can't guarantee. **New preferred terms: "system-selected provider" or "automatically selected provider."** The backend already runs a 15-rule deterministic logic to assign a provider; that decision is currently hidden from the user entirely (worse than just mislabeled) — Jean is working to expose it earlier in the UI (see [[project_collection_orchestration]] Round 27, same week). Current cart shows no provider at all, which makes the gap more acute. Consensus: treat system selection as a "dumb recommendation" for now, with a smarter engine possible later — don't over-promise sophistication in the copy or UI either.

**Three user journeys Yordan wants visualized (concrete next Figma deliverable, owned by Dominic):**
1. See the system-selected provider (e.g. Planet).
2. Override it manually (e.g. switch to Vantor), then revert back to system selection.
3. Set advanced options for the selected provider.

**New framing once a provider is picked:** the user isn't just choosing a provider, they're choosing a **provider-specific product definition** — resolution, AOI restrictions, and any advanced settings all bundled with that choice. The cart may need richer detail to reflect this bundling, not just a provider name.

**Advanced options have an unresolved dual role, flagged as a real UX problem to solve, not yet decided:**
- Advanced options are currently hidden and not contextually surfaced — users can't tell which provider offers which feature (e.g. surface reflectance, max acquisition angle) without manually drilling into each one, likely suppressing usage.
- They play two conflicting roles depending on *when* they're set: **as a filter** (set max off-nadir angle before picking a provider → can silently shrink 12 options down to 2) vs. **as finishing touches** (set after choosing a provider → finalizes the order). This ambiguity needs resolving in the UI, not just the copy.
- Two placement approaches discussed: **post-add-to-cart modal** (consistent with existing upsell/recurring-order patterns, less scope, but user may miss the window or forget earlier choices) vs. **inline pre-cart, next to the selected provider** (more contextual, lets the user configure before committing, better for reviewing a cart with multiple orders). Yordan leans inline pre-cart; Dominic notes the expandable-footer approach (the Round-2026-10-07 "option 3" direction above) blocks access to the resolution slider if advanced options get crammed in there too. **No final call made** — explicitly flagged to decide before the next sync.

**Action items:** Dominic to update the Figma designs with the revised "system-selected provider" language and the three override flows above. Team to decide advanced-options placement (modal vs. inline) before the next sync. Jackson to review Yordan's prototype posted in the Product Internal Slack thread (advanced-options flow + provider-selection detail).

**How to apply:** when naming this concept in any new design work, use "system-selected provider" / "automatically selected provider," not "expected" or "recommended" — both now explicitly rejected in successive syncs. Don't resolve the advanced-options placement question unilaterally; it's an open team decision as of 2026-10-13.
