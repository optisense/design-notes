---
name: project-rowan-launch-analytics
description: "Paul's \"Rowan Before & After Launch Analysis\" artifact (shared 2026-09-14) — adoption/engagement/revenue impact of the Rowan launch, plus real customer friction points and the tasking-chip underperformance finding"
metadata: 
  node_type: memory
  type: project
  originSessionId: 08a1247f-ec5c-4ea8-87d8-8c739b944682
  modified: 2026-09-14T18:40:32.580Z
---

Source: artifact shared by Paul, "Rowan: Before and After" (`https://claude.ai/code/artifact/23d42006-581f-43e2-a239-8b085b5850b1`). Compares 25 days pre-launch (Aug 1-25) vs. 16 days post-launch (Aug 26-Sep 10). Raw HTML saved locally for deeper digging: `/Users/jacksonjewett/.claude/projects/-Users-jacksonjewett/08a1247f-ec5c-4ea8-87d8-8c739b944682/tool-results/artifact-23d42006-1789163244-52d1.html`.

**Headline**: 2.2x site-wide acceleration across adoption, engagement, and revenue — and it held, not just spiked: the worst post-launch day still beat the best pre-launch day.

## Adoption
- Signups: 75 → 266/day (3.5x)
- Active daily users: 854 → 2,002 (2.3x)
- Signed-in daily users: 208 → 437 (2.1x)
- 50% of active users now query Rowan; 72% of *new* accounts use it

## Engagement
- Button presses doubled: 5,687 → 12,670/day
- 14,562 people asked Rowan questions in the window; half of all messages start from the welcome page
- 74% ask just one question; 1,562 people sent 4+ messages
- 16,868 typed messages categorized by intent — top asks: pricing upfront (537), capability verification (327), live/same-day imagery (305)

## Revenue
- Median daily item value: $6,495 → $8,413 (+30%)
- Rowan-using buyers = 45% of buyers, 43% of order value
- New-account buyers using Rowan spend **2x more** than non-Rowan new buyers ($158 vs $84/buyer)
- 7-day cohort value up 2.4x — this held even though the 24hr conversion *rate* dropped (30%→9%), which reflects a much wider top-of-funnel, not worse conversion quality

## Real customer friction points (from 5 detailed conversation case studies in the artifact)
1. Archive latency isn't communicated upfront — customers expect near-instant delivery
2. Free open-data paths sometimes land on unexpected paywalls
3. Browser back button wipes conversation state — no session persistence
4. No on-demand resolution samples available before purchase

## Design-relevant finding — tasking chip underperforms badly
The tasking starter chip converts at **3.7%** vs. the archive chip's **10.6%**, despite better screen placement. People who bypass both chips and type a freeform question convert at roughly **2x** the tasking chip's rate. Paul's implicit fix: collect location/AOI input *before* showing the tasking chip, or drop the intermediate question entirely and go straight to freeform input. Relevant to any future work touching Rowan's welcome-screen starter prompts — see [[project-welcome-screen-analytics]] and [[reference-argus-button-presses-data]] for the earlier, related panel/rail usage findings this connects to.

How to apply: this is real launch-validation data for the "more Rowan outside the chat box" direction already being pursued (see [[project-rowan-v2-exploration]]) — the revenue/engagement lift is strong enough to justify continued investment, and the tasking-chip finding is a concrete, scoped UX fix worth raising separately from the bigger table/gold-card work.
