---
name: project-provider-radio-card-wiring-fixes-20261223
description: "12/23 fixes to Tasking/Provider Radio Card (Library 5974:1116) after Ryan's review: props wired, copy, hover border; what is still open"
metadata:
  node_type: memory
  type: project
  originSessionId: 4d083eaa-9575-4bdc-aa5b-0435c4510a29
  modified: 2026-12-23T16:34:21.720Z
---

Ryan's review of the moved Provider Radio Card (set `5974:1116`, Tasking page `626:1304` in Constellation Library). Jackson approved fixes in Constellation ("fix what we can").

Done 12/23 (in Library, NOT yet published at the time, publishing is Jackson's step):
- Only the first 8 of 32 variants were wired; bound text/icon/visibility props on the other 24 (Hover + Legacy). Verified with a temp instance that Provider/Price/Resolution carry across Hover/Legacy. Warning variants use separate Area Warning Text / Likelihood Warning Text props (by design).
- Default Resolution text changed "30 cm per pixel" to "30 cm class" (prod says "N cm class").
- SkyFi Hover border moved from primitive `colors/brand primary (consumer prod)/500` to semantic `text/fg muted (custom)` (#71717a, near-identical). Offered Ryan the option of a proper "border hover" token. Legacy hover already used `theme/brand/border highlight`.

Decisions: keep Legacy cards for now, no Accent rename. Wait on Ryan before building the Excluded state.

Prod facts (app.skyfi.com/tasking): no truly disabled card; when the AOI is too small cards drop under an "Excluded" heading with an orange triangle + "AOI area is too small" / "AOI side is too short", no likelihood/info icon/caption, radios not disabled. The (i) icon next to likelihood opens a popover. Figma component has no Excluded state yet.

**Why:** Ryan flagged unwired props, primitive hover token, legacy naming, disabled state, per pixel vs class, icon. **How to apply:** next step is an Excluded variant/warning-row prop built in Staging first, after Ryan weighs in. See [[project_provider_radio_card_strategy]].
