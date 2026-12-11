---
name: project-tasking-cart-funnel-analysis
description: "First pass at tasking/cart click-through funnel analysis (per a 2026-09-08 Jackson/Paul discussion) — overall funnel, novice/expert split, and a blocked Rowan-journey comparison"
metadata: 
  node_type: memory
  type: project
  originSessionId: f61253e5-cf45-48c8-a955-535df2d34046
  modified: 2026-11-03T16:36:58.639Z
---

Follow-up to [[project-customer-pain-points-analysis]]. Jackson asked Argus to pull tasking→cart click-through data per a discussion with Paul the day before; ran three angles: step funnel, novice-vs-expert, Rowan-assisted-vs-manual. Methodology: `PAGE_VIEWS_CLEAN.CONTEXT_PAGE_PATH`, last 90 days as of 2026-09-09, matched on `/tasking`, `/tasking/%` (provider config), `/cart`, `/cart/success`.

## Overall funnel (page-view based, all visitors incl. anonymous)
16,859 reach `/tasking` → 4,209 reach a provider subpage (25.0%) → 3,842 reach `/cart` (22.8% of total, 91.3% of provider-reachers) → 1,923 reach `/cart/success` (11.4% of total, 50.1% of cart-reachers).

## Novice vs. expert (logged-in, unlocked accounts only, joined on email)
| Experience level | Visitors | → provider | → cart | → success | cart-to-purchase |
|---|---|---|---|---|---|
| Not specified | 1,439 | 182 | 614 (42.7%) | 603 | 98.2% |
| Novice ("all new to me") | 1,066 | 51 | 537 (50.4%) | 605 | **112.7%** |
| Intermediate ("know but never used") | 632 | 31 | 381 (60.3%) | 375 | 98.4% |
| Expert ("experienced in EO data") | 579 | 62 | 361 (62.3%) | 301 | **83.4%** |

Directionally consistent with the diagnostic report's finding that experts abandon checkout more (lowest cart-to-purchase rate here too, 83.4%). But **don't trust the absolute percentages** — novices show a mathematically impossible 112.7% (more people hit `/cart/success` than `/cart` itself). That means a meaningful share of purchases — especially for novices — never generate a distinct `/cart` page view at all, most likely because they go through an in-page cart drawer/modal rather than a full page navigation. Same likely explains why so few users (4,209 of 16,859) show a `/tasking/{provider}` page view relative to how many reach cart/purchase — provider selection may often happen in-place without a route change. **This is a real methodology gap, not a real behavior finding**: page-view-based funnels under-detect any step that's a modal/in-page-state change rather than a full navigation. Worth flagging to Paul — `BUTTON_PRESSES_CLEAN`/`ITEM_HISTORY_CLEAN` (session- or item-level, see [[reference-argus-snowflake-scope]]) would likely give a more accurate step-by-step picture than `CONTEXT_PAGE_PATH` alone.

## Rowan-assisted vs. manual journey — blocked
Tried to flag users with any `ROWAN_MESSAGES_CLEAN` activity in the same 90-day window and compare their tasking/cart conversion to everyone else. **Every one of the 14,664 Rowan messages in that window has a null `EMAIL` field** — the table's only usable identifier is `USER_ID`, which is a long hashed/opaque string that doesn't match the plaintext email used as `USER_ID` in `PAGE_VIEWS_CLEAN`/`ALL_USERS_CLEAN.EMAIL`. This is exactly the "Rowan user IDs are obfuscated" issue Paul flagged on the 2026-09-08 call as something he needed to double-check — this confirms it's a live, total blocker right now, not just a minor gap. **This comparison can't be run until Paul resolves the Rowan↔user identity mapping** (either backfills `EMAIL` or shares the hash function/salt used for `USER_ID`).

## Correction: the "25% reach a provider page" number is not a drop-off signal
Dug into why only ~25% of `/tasking` visitors hit a `/tasking/{provider}` subpage (2026-09-09 follow-up). Two findings:
1. **Most `/tasking` traffic is anonymous, not order-intent traffic**: 73% of `/tasking` page views (18,091 of 24,680) have no logged-in user — 18,712 distinct anonymous IDs vs. only 2,004 distinct logged-in visitors, same pattern as the Welcome-screen 89%-anonymous finding.
2. **Even real taskers mostly never visit a provider subpage**: of 233 people who placed an actual completed tasking order in the window, only 35 (15%) ever hit `/tasking/{provider}`. Provider/sensor selection for the large majority happens in-place on the base `/tasking` route (panel/map state, no route change) — the provider subpage is an optional/separate route, not a required funnel step.
3. **The `/cart`→`/cart/success` numbers in the funnel above are NOT tasking-specific** — those checkout pages are shared with Archive purchases, and Archive item volume (17,960 in-window) outweighs Tasking (930) ~19x. Most "success" counts in the overall/experience-level funnel tables above are almost certainly riding on Archive checkouts, not Tasking ones. A true tasking-only cart funnel needs to gate on `ITEMS_CLEAN.ITEM_TYPE = 'TASKING'` directly, or require a `/tasking` visit earlier in the same session, rather than using shared page paths.

## Rebuilt tasking-specific conversion (2026-09-09): 5.76% baseline, by industry, and the real drop-off point
Rebuilt the "click orderNewImage OR visit /tasking → complete a real TASKING item" number properly (logged-in only, 90-day window, `ITEMS_CLEAN.ITEM_TYPE='TASKING'` as the finish line instead of shared `/cart/success`). **Baseline: 2,241 entered, 129 completed = 5.76%.**

**By industry** (entered / completed / rate, min 15 entrants): Finance 49/9/**18.4%**, Oil Gas & Energy 34/6/**17.6%**, Mining 33/5/**15.2%**, Forestry 24/3/12.5%, Land Management 19/2/10.5% — well above baseline. Real Estate 57/1/**1.8%**, Architecture & Engineering 90/2/**2.2%**, Education & Research 155/4/**2.6%**, Journalism 18/0/**0%**, Logistics 15/0/**0%** — well below. "Not specified" (no industry on file) is the single largest group, 944 of 2,241 (~42%), converting near baseline at 5.4%.

**The real drop-off point (this is the important finding)**: pulled actual in-flow button events (`BUTTON_PRESSES_CLEAN`: `draw-aoi`, `sensor`, `provider-clicked`, `cancel-aoi`, `goToCart`/`addToCart`) for the full 2,241-person cohort:
- Only **380 (17.0%)** ever draw an AOI on the map at all.
- Of those, **180 (47% of AOI-drawers)** explicitly cancel the AOI they just drew.
- **152 (6.8%)** get as far as explicitly selecting a provider — and of those, **129 finish (85% completion rate)**.
- **324 (14.5%)** take a "go to cart"/"add to cart" action.

**Conclusion: this is not a checkout-abandonment problem, it's a first-interaction problem.** Once someone commits far enough to explicitly select a provider, they finish 85% of the time. The leak is entirely upstream, at the AOI-drawing step.

**Engagement-level bucketing confirms this starkly**: bucketed all 2,241 by count of tasking-flow button actions taken — **49.3% (1,104 people) take zero tracked actions at all** after entering (1.0% of these still somehow complete — likely via untracked/API paths). Completion rate climbs cleanly with engagement: 1–3 actions → 6.4%, 4–10 actions → 14.8%, 10+ actions → 18.5%. The flow works reasonably well for people who actually try it; the problem is that half of all entrants never try anything.

**Caveat**: no dwell-time/duration field exists in this data (no session-duration source found) — action count was used as an engagement proxy, not literal time-on-page. A real session-duration/heatmap source (ties to the Hot Jar idea in [[project-customer-pain-points-analysis]]) would sharpen this further.

**Design implication**: reframes the whole tasking-flow problem away from "smooth out checkout" (which was the diagnostic report's finding, but that's specifically an *expert-user* checkout-abandonment pattern) toward "make the AOI-draw/map interaction more discoverable and inviting at the very front door" — that's where ~83% of entrants are actually being lost, not at cart or checkout.

## Correction (2026-09-09): @skyfi.com accounts were not excluded, and it mattered
Jackson caught that none of the queries above filtered internal `@skyfi.com` emails — confirms this is not automatic per [[feedback-argus-data-trust]] and needed re-verifying every time, exactly as flagged in [[project-customer-pain-points-analysis]]. Impact on the industry/engagement/funnel pull: 144 of 2,241 entrants (6.4%) and 18 of 129 completions (14%) were internal accounts.

Corrected (customers only, `EMAIL/USER_ID NOT ILIKE '%@skyfi.com'`): 2,097 entered → 341 drew an AOI (16.3%) → 97 selected a provider (4.6%, down hard from 152) → 240 took a cart action (11.4%) → **111 completed (5.29%**, was 5.76%). Overall rate barely moved, but **the "85% close rate once you select a provider" claim from the uncorrected pull does not hold** — internal accounts were 36% of everyone who clicked "select provider" (55 of 152), wildly out of proportion to their 6.4% cohort share; corrected, completions (111) now exceed provider-selections (97), confirming `provider-clicked` isn't a strict gate before completion (some real completions skip that specific button). Retracted that framing.

Engagement buckets corrected: 0 actions 1,077/10/0.9%, 1–3 actions 632/41/6.5%, 4–10 actions 292/45/15.4%, **10+ actions dropped from 146→96 users and 27→15 completions (18.5%→15.6%)** — staff were 34% of the top engagement bucket and 44% of its completions (thorough QA testing looks like power-user behavior). Core conclusion (half bounce immediately at zero engagement, AOI-draw is the real leak point, not checkout) survives the correction; the top-bucket magnitude does not.

**Standing rule going forward for this thread**: always add the `@skyfi.com` exclusion by default on any future pull here, don't wait to be asked.

## Jackson's synthesis: takeaways & design implications (2026-09-09, all numbers customer-only/corrected)
**Headline**: not a checkout problem — a discovery/engagement problem. 5.29% overall completion, but only 16.3% of entrants ever draw an AOI at all; once someone engages, the flow converts reasonably (0 actions→0.9%, 1–3→6.5%, 4–10→15.4%). The leak is front-loaded, not late-stage.

Industry breakdown (corrected, min 15 entrants): Finance 19.1%, Oil Gas & Energy 18.2%, Mining 15.2%, Forestry 12.5%, Land Management 10.5% — well above baseline; Real Estate 1.8%, Architecture & Engineering 1.2%, Education & Research 2.6%, Journalism/Logistics 0% — well below. "Not specified" is the largest single bucket (861 of 2,097, ~41%) at 4.9%.

**Design priorities drawn from this:**
1. **Fix the front door, not the finish line** — half of entrants never interact with the map/AOI tool at all; this is a much bigger, earlier leak than the expert-checkout-abandonment problem from Paul's diagnostic report ([[project-customer-pain-points-analysis]]), which affects a smaller, already-engaged population. Worth a fresh-eyes pass on whether `/tasking`'s landing state makes "draw a shape here" obvious (example/default AOI, empty-state prompt, etc.).
2. **Don't design one tasking flow for every segment** — 10x conversion spread by industry suggests very different walk-in confidence/intent (Oil&Gas/Mining/Finance likely arrive with a specific site in mind; Real Estate/Architecture/Education may be casually browsing and need more guidance before committing to an AOI). Consider testing a lighter-weight "show me what's available here" entry for low-converting segments.
3. **Capture/improve industry data earlier** — 41% of entrants are unsegmented, capping how far this analysis (or any segment-targeted design work) can go.
4. **Deprioritize cart/checkout polish for this specific flow** for now — that part of the funnel already works relatively well for the small population that reaches it; ROI is much higher upstream.

**Caveats carried forward**: page-view/button-press based, not a strict session-ordered funnel; action count is an engagement proxy, not real dwell time (no duration field exists); this hasn't been cross-checked against whether Paul's own diagnostic-report numbers also need the `@skyfi.com` correction.

## AOI upload vs. draw (2026-11-03, web, 90 days, logged-in, @skyfi.com excluded)
1,302 users started an AOI: draw-only 660 (51%, 37.6% placed any order), upload-menu-only 500 (38%, 21.4%), both 142 (11%, 45.8%). Upload is measured only by `searchbox-open-upload-menu(-login)` button presses (opening the menu, not a completed upload); `draw-aoi` fires on drawing start. **Instrumentation gap**: `UPLOAD_AOI_SUCCESS/FAILURE` tables exist only for mobile (`SKYFI_MOBILE_APP`, `SEGMENT_PROFILES`, `UTEST_PROD_DEV`) — 28 successes vs 97 failures in 90 days (~78% failing, consistent with Paul's 84%). Web has no completed-upload event; ask Paul to add one. "Any order" rate is not tasking-specific. Hypothesis (unverified): web upload-menu-only users convert lower because of silent validation failures, see [[project-aoi-import-validation]].

## Next steps
- Flag the modal/in-page-navigation undercounting issue to Paul — worth checking `BUTTON_PRESSES_CLEAN` (`ACTION_ITEM_ID`) for tasking/cart-specific button IDs as a more reliable step signal than page views.
- Rowan-vs-manual journey comparison is blocked until the Rowan user-identity mapping is fixed — don't re-attempt with the same join until Paul confirms a fix.
- If deeper session-level sequencing is needed later (strict ordered funnel, not just "reached at least"), would need a session ID Fivetran/Segment probably supplies elsewhere in the raw `SEGMENT_PROFILES`/`WEB_APP` schemas, since `PAGE_VIEWS_CLEAN` has no session column — another good "search beyond the 11 tables" candidate per [[reference-argus-snowflake-scope]].
