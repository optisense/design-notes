---
name: feedback-argus-data-trust
description: "Treat Argus/Claude-on-Snowflake output as directional insight, not verified fact — Paul's standing caveat from the 2026-09-08 analytics call"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: f61253e5-cf45-48c8-a955-535df2d34046
  modified: 2026-09-08T16:03:27.546Z
---

Don't treat Argus/Claude-on-Snowflake results as ground truth, even when the numbers look clean and specific. Use them to spot **trends and relative comparisons** ("this industry has more Zendesk tickets than that one," "this segment is more active") rather than as a fact to repeat verbatim without checking.

**Why:** Paul O'Neill (owns Argus/analytics) said this is exactly his own workflow friction — every time he shares a produced analysis, he has to go back and double-check it himself, because some findings cite a mechanism or table he can't immediately verify (e.g. a claim that "mobile AOI file uploads are failing" that he didn't recognize the data source for until he traced it back). Source data can also be genuinely messy (inconsistent spellings, near-duplicate categories) even in the "cleaned" tables — see [[reference-argus-snowflake-scope]].

**How to apply:**
- Before presenting an Argus finding to someone else (product, eng, a stakeholder), sanity-check anything specific/surprising — ask Argus to show the underlying source rows/table it pulled from, or request a CSV of the raw data behind a stat.
- Confirm whether internal SkyFi/test accounts were excluded before trusting funnel/conversion numbers — this isn't automatic across every query even though the Argus skill is written to exclude SkyFi emails by default (Paul was actively re-checking this as of the 2026-09-08 call). See [[project-customer-pain-points-analysis]] open items.
- It's fine — expected, even — to ask Argus clarifying follow-ups or tell it to double-check its own prior answer.
