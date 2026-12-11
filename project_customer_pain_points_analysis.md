---
name: project-customer-pain-points-analysis
description: "Joint initiative with Paul (data) to map customer segment pain points via Argus/Snowflake — segmentation approach, the 2026-09-08 diagnostic report findings, and open next steps"
metadata: 
  node_type: memory
  type: project
  originSessionId: f61253e5-cf45-48c8-a955-535df2d34046
  modified: 2026-09-08T16:03:06.401Z
---

Kicked off from a 2026-09-08 call with Paul O'Neill (owns Argus/analytics) after Jackson found Zendesk-ticket-only analysis too "gray area" to turn into real design takeaways. See [[reference-argus-snowflake-scope]] and [[feedback-argus-data-trust]] for the methodology guidance that came out of the same call.

## Segmentation approaches Paul recommends
- **Industry** (self-reported at signup) — good first cut, but ~50% of TTM signups lack this field (see report below).
- **Commercial vs. Consumer email** — the highest-leverage split: **commercial users are ~20% of signups but ~80% of revenue**, so pain points there should outweigh consumer pain points in prioritization even when consumer complaints are louder in raw ticket volume.
- **User experience level** (self-reported field).
- **Free-form use-case text** — e.g. searching signup use-case strings for "monitoring" and monitoring-adjacent words to find repeated-workflow segments.

## The 2026-09-08 diagnostic report (Paul → Jackson)
Full artifact: https://claude.ai/code/artifact/fc7e2ba9-a482-4866-b308-9d7062ef8b7c — "SkyFi Product & UX Diagnostic," built from 11 warehouse tables, **customer accounts only** (window: 1 Sep 2025–31 Aug 2026). Re-read the artifact directly for full tables rather than trusting numbers to stay current here.

**Core metrics:** Tasking completion 65.6% vs. Archive 96.9%. Mobile AOI upload failure rate 84% (463 failures vs. 82 successes, Oct 2023+). White-label (Planet/Vantor) AOI-watch email alerts: **100% failure**, vs. 0% on the SkyFi-branded tenant. Signup-to-order conversion 7.4% overall (Commercial 17%, Consumer 5%).

**Critical issues flagged:**
1. **Tasking delivery gap** — ~1,010 orders promised by the UI but failed in the pipeline. Root cause is provider capability + tasking window length, not industry: SIWEI (49.5% completion) and GEOSAT (39.4%) badly underperform ICEYE US (91.1%); longer windows help a lot (15–30 days: 72.1% success vs. 4–7 days: 55.6%).
2. **White-label notification outage** — AOI Watch emails never worked end-to-end for Planet/Vantor tenants (this is the "AOI watch emails" table Paul mentioned on the call not even knowing existed until he went looking).
3. **Mobile AOI upload friction** — three stacked defects: missing UI entry point, undocumented complexity constraints, and incorrect Pro-tier gatekeeping hitting existing Pro users.
4. **Checkout drop-off skews toward experts, not novices** — Consumer 10.1% / Commercial 9.5% expert abandonment vs. 5.2% / 3.1% for novices. Hypothesis: experts are rejecting something (license terms, delivery estimate, spec) that's only shown at the final checkout step.
5. **Imagery-quality-expectation mismatch** — marketing tier names ("Ultra High," "Super High") read as specs but don't map to actual GSD/sun angle/band count; 1,466 opens of the sample-package modal by 831 customers shows people actively hunting for real technical ground truth the UI doesn't surface earlier.

**Segment/support divergence:** Consumers over-index on order-status/delivery and platform how-to tickets; Commercial over-indexes on licensing/access, broken notifications, and API integration — "one interface is currently doing both jobs and neither well" per the report.

**By-segment tasking/search stats:** Defense has the highest ticket rate (39/100) and searches most (17.3/user) with mid conversion (20.6%); Real Estate has best tasking success (72%) and search conversion (28.6%); Education & Research searches least efficiently (4.8/user, only 14% conversion, weakest of the named segments).

## Design implication already drawn (Jackson, from the Rowan discussion on the same call)
Rowan's chat-only interface surfaces a good suggestion (e.g. "here's the Hoover Dam AOI") but gives no way to action it directly into the actual ordering flow — user has to manually rebuild the AOI/order themselves. This is a live example of exactly the problem [[project-rowan-home-integration]]'s "inline actions, not chat-only" direction is meant to solve; worth using as a concrete before/after case when justifying that direction to engineering.

## Open items / next steps (as of 2026-09-08)
- **Paul to verify**: whether SkyFi-internal employee accounts are actually excluded from segment/journey analyses generally (the 2026-09-08 report itself states "customer accounts only," but Jackson's broader question on the call — do search-count/drop-off numbers include internal SkyFi testers — was about the wider Argus workflow, not just this one report). Don't assume other ad hoc Argus pulls have this filter applied; ask/verify per-query.
- Paul is investigating the AOI-watch-email and mobile-AOI-upload failures further (highest priority since both disproportionately hit paying/Pro commercial users).
- Paul owes a "Rowan update" (button-press + ordering + Rowan free-text combined, segmented by high-value use case/customer) — was 8 days overdue as of this call.
- Paul is setting up a data deep-dive session with product/design next week, looping in Ozzy and Mike, to get feedback on what's worth analyzing further.
- Idea-bucket (not committed): a Hot-Jar-style session-replay/heatmap tool — SkyFi apparently had something like this before and dropped it; Paul unsure if cost is the blocker. Raised by Jackson as something worth revisiting if cheaper options exist, since click-stream data alone doesn't show hesitation/hover/stall behavior.
