---
name: project-design-sync-20261216
description: "Design Sync with Ryan on 12/16/2026: Duet/Constellation, capture attempts direction, Rowan Resources bugs, Pro gating + brand decisions, action items"
metadata:
  node_type: memory
  type: project
  originSessionId: ed93b942-1456-44ab-be43-6982e7a53a15
  modified: 2026-12-16T21:54:55.749Z
---

Weekly Design Sync, Ryan + Jackson, 2026-12-16 (Granola note id not_ftuj9gkn5qtjd8). Part of the series in [[project-design-sync-20261005]].

**AI tooling / Constellation**
- Grok does nothing useful on the Constellation audit repo (asks for clarification). Ryan uses Claude Duet ($500 extra credits, ~$75/day budget, 21 tasks done, auto-grabs audit issues when budget has capacity).
- Duet went rogue overnight: changed button/input heights to Chakra V3 sizes. Ryan reverted all but one value; version snapshots saved in Constellation. Watch buttons/inputs for leftovers.
- Ryan's plan for size-change tickets: make v3, deprecate v2, auto-replace by measured size, do it during the brand refresh when eng can help fix breakage.
- "2,000 changes" in Constellation = semantic token/primitive cascades. Close/reopen file refreshes. Ryan will batch big pushes to end of day/week, maybe local overrides in screen archive file.
- Figma agent reliable for ~1.5 months (tweaks, populating tables, prototype wiring); weak on scrollers/expanders.

**Point-based tasking:** CX + Mike signed off. Wrap before holidays, eng estimates/grooming in Jan (roadmap starts mid-Jan). See [[project-point-based-tasking]].

**Capture attempts (Domino tracker page, Ryan):** dropped the top-section indicator (overlaps ~100-switch conditional badge component). Preferred: capture attempt card at top of Item History (or History expander nests all). Progress tracker placement undecided (above history if newest-first; Jackson slightly leaned footer/below). PRD "last update" card too verbose, show on all items, keep terse. Jordan has not commented on 2 iterations; Ryan wants his input before refining 30+ frames, then will use Jackson's Order Detail cards from Staging. See [[project-capture-attempt-feedback-and-no-provider-state]].

**Rowan Resources testing (for Kim):** AOI desync after context change, no blocking msg/undo, slow, search ignores location fields, clicking tagged item only copies message, two different @ menus (revert to original single menu, no stacked windows), Resources vs Saved AOIs metadata mismatch (add timestamp), AOI label corrupts to numeric code. Ryan: label drawn shapes "Unsaved AOI" with save action; Paul's data: AOI savers ~40% more likely to purchase and return. Colors (orange projects, blue images) liked.

**Pro gating / brand:** Jackson's Pro audit lives on a new page in the SkyFi Pro Figma file. Toast/alert/alert-inline: pare 3 Chakra patterns to 1-2 with usage rules; colored button variant too heavy, ok to delete; gray strokes invisible (idea: stroke matches icon color). Asya strongly against neon yellow on CTAs/sidebars, ok as highlight or reserved for Pro. Ryan proposes opacity-based hover/disabled (50% disabled, 90% hover) instead of fixed grays. Open: shared vs separate badge/color for Pro/Team/Enterprise. Want proactive upgrade surfaces (e.g. "5 Open Images/month"); Asya supports parallel work. Recurring orders limit of 1 in Pro: Ryan overruled by group (Emil led). See [[project-skyfi-pro-2027-tier-plan]], [[project-pro-gating-pattern-audit]].

**Action items**
- Jackson: ping team to get eng into point-based tasking queue; try Duet on Constellation audit repo; update computer.
- Open: ask Jordan what "design magic" means on the billing/default payment method page (UX fixes vs visual polish; Jordan said UX is rough; Brent built it, Jackson already gave basic feedback).
- Ryan: get Jordan's input on capture attempts; work on rebrand screens, maybe show at Frontend Guild 12/17.

**Why:** records what was agreed so later sessions don't relitigate it (see [[feedback-dont-relitigate-agreed-plans]]).
**How to apply:** check this before touching capture attempts layout, Rowan @ menu/AOI states, Pro alert/toast patterns, or neon yellow usage.
