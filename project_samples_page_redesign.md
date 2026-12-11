---
name: project-samples-page-redesign
description: "Samples page redesign / Sample Images Revamp (SFEC-1088) — PRD found, Phase 1 shipped to prod 2026-09-21, now in active testing"
metadata: 
  node_type: memory
  type: project
  originSessionId: 80ef15e8-93b1-45e6-89b6-ce57c0adeae7
  modified: 2026-09-22T14:43:02.333Z
---

**UPDATE 2026-09-22 — PRD found, Phase 1 shipped, testing underway.** This is tracked as Epic **SFEC-1088 "Sample Images Revamp"** (assignee Angel Stoyanov, reporter Aspeya Aleksieva, designer Dominic Distretti). PRD: [Sample Images Feature Revitalization (2026)](https://optisense.atlassian.net/wiki/spaces/PROD/pages/1625260033/Sample+Images+Feature+Revitalization+2026) (Document status DONE, Feature Status ON HOLD as of last edit). Figma: https://www.figma.com/design/ntBsOzcYSDz7IRVEfZL3o3/Samples-Page

Phase 1 scope: Optical/SAR switch, provider nav (Optical: Siwei/IMPRO/Planet/Vantor/Sentinel 2/Vexcel/Satellogic/Geosat/Near Space Labs/Urban Sky; SAR: ICEYE US/Umbra/Sentinel 1), resolution filtering, ICEYE/Umbra capture-mode education, per-provider spec table, view-on-map, authenticated download, Vantor EULA gate, entry points (tasking flow, archive preview, cart), standalone deep-linkable `/sample-preview`. Seasonality was cut from Phase 1. Phase 2 (`/sample-gallery`, no login/download required) is separate/future.

**Auth model (confirmed from PRD FR-3.3/US-06):** Browsing/filtering/viewing `/sample-preview` requires **no login**. Login is required only at **Download** (triggers auth modal, then auto-downloads). Vantor downloads add an extra EULA acceptance modal after login, stored per-user (not per-browser) so it doesn't re-prompt same-session.

**Went live in prod 2026-09-21** — announced in Slack #_ (channel C08UEEJ0Y0Y) by Angel Stoyanov. Test owners Yordan Vasilev/Asya, with Mike covering while they're out; Jackson nominated as a tester alongside Alicia Williams and Rosie Gavin. Shared test plan: [Google Sheet](https://docs.google.com/spreadsheets/d/1qaVHsZOZZZxUe6ZVmhQif43BvwOwI6P_9MuKyqJbH78) — 21 test rows + an ideas/improvements tab. Bugs get logged directly on the SFEC-1088 epic.

**Known bugs already logged from this test round (don't re-log):** SFEC-3504 (feature flag blocks testing as a logged-out/guest user — affected Mike's rows 1/12/18), 3505 (missing spec tables for Vantor/SIIS/Satellogic), 3506 (missing Sentinel 1 as a SAR provider), 3507 (SIIS shows 25cm instead of 15cm), 3509 (Umbra scene size wrong — shows 16km² vs actual 25km²), 3510 (incorrect attribution on some providers), 3511 (tasking-flow sample modal has no close button, only back).

**Pre-existing known bugs, also don't re-log:** SFEC-3222 (Sentinel 2 wraps), 3223 (slider vs. provider availability), 3235 (image cropping), 3236 (label alignment), 3239 (Learn More incomplete), 3241 (sticky header), 3243 (corner radius).

**Open question for Aspeya:** Vantor EULA acceptance's cross-session behavior isn't specified in the PRD — relevant to judging test rows 15/16.

**Historical context below (pre-PRD, 2026-09-15 CX/Design Sync) is superseded by the above but kept for design-rationale history:**

Reviewed 2026-09-15 in the CX/Design Sync (Dominic, Rosie, Ryan Arnaudin, Claire, Evelyn Villarreal, Alicia Williams, Tyler Pantle, Jackson). Jackson walked the group through his Figma designs (San Francisco AOI, refreshed from a Jan/Feb push that stalled). New elements: "Order New Image"/"Explore Existing Images" CTAs, cleaned-up categories, SAR capture-mode controls, download-package popup, spec details (data source/spectral bands/resolution) below the preview. Gaps vs. current dev build: no thermal category yet (added after these designs), Vantor/EULA copy in the download popup is outdated.

**Slider affordance bug (Claire/Evelyn flagged):** the resolution slider reads as continuous/draggable but many providers (e.g. Vantor: 30cm/50cm only) only offer discrete stops — needs tick marks/notches. Already being discussed with Ryan Arnaudin. Related to, but not yet reconciled with, the separate tasking-revamp discrete-buckets-vs-range-slider question (see [[project_blacksky_provider_integration]] context) — no decision yet on how the two interact.

**Open strategic debate — use-case-organized vs. generic comparison page:**
- Alicia's pitch: reorganize Samples around personas/use cases (data-center monitoring, agriculture, port monitoring) instead of one generic AOI (currently San Francisco) — argues current page doesn't map to what customers actually ask for (e.g. "monitoring data centers at different resolutions").
- Evelyn's counterpoint: risk of overwhelming first-time users trying to just grasp GSD/pricing tradeoffs; that kind of use-case storytelling might belong on the **marketing site** instead (funnel top-of-funnel visitors to BD), while Samples stays the more neutral "compare providers/resolutions in one place" tool. Also flagged mobile as an underweighted consideration.
- Landed on: compelling direction, worth prioritizing by known demand (data center monitoring has real demand now; agriculture doesn't), but needs its own conversation about Samples-vs-marketing-site purpose before committing — not decided, no owner/timeline yet.

**Other ideas floated, unresolved:**
- Auto-inject sample imagery into org accounts as free "demo" orders so customers can run analytics/downloads on real order flow — needs clear labeling + a removal affordance to avoid confusing customers about what's real vs. demo data. Flagged as "way more complex than we can solve on this call."
- Category/naming taxonomy is inconsistent across providers — e.g. filtering by "multispectral" excludes Vantor even though Vantor is multispectral; Sentinel-1 (SAR) vs Sentinel-2 (optical) both being "open data" raises the question of whether open data should be its own category vs. staying under each sensor type. Group agreed naming needs a broader cleanup pass — no owner/timeline set.

**How to apply:** PRD now exists and Phase 1 is live — for new work, check the PRD/epic/test sheet above for current state rather than assuming the pre-PRD designs are final scope. The use-case-vs-generic strategic debate below was never resolved as part of Phase 1 and may resurface for Phase 2 (`/sample-gallery`).

Related: [[project_blacksky_provider_integration]], [[reference_skyfi_design_process]]
