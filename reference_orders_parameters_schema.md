---
name: reference-orders-parameters-schema
description: "ORDERS.PARAMETERS JSON schema in Snowflake (sensor/provider/off_nadir fields) and the missing Advanced-Options click instrumentation, found while scoping BlackSky data needs"
metadata: 
  node_type: memory
  type: reference
  originSessionId: 643295de-52a2-4aab-918a-3566a05b7766
  modified: 2026-09-09T16:59:44.515Z
---

`PROD_SKYFI_DWH.SKYFI_PUBLIC.ORDERS.PARAMETERS` is a VARIANT holding the actual order config payload, keyed by numeric string indices at the top level. Each entry is either an ARCHIVE/TASKING item directly, or an INSIGHT-type product wrapping a nested `items[]` array (each with its own `item_type`). Useful fields on TASKING items: `sensor` (DAY/SAR/STEREO/THERMAL — no NIGHT value seen as of 2026-09, since optical night isn't a shipped product yet), `provider`, `required_provider`, `max_off_nadir_angle`, `tasking_window_start_date/end_date`. Flatten with `LATERAL FLATTEN(input => o.PARAMETERS)`.

**Caveat:** `required_provider` and `max_off_nadir_angle` are populated on ~100% of TASKING records regardless of whether the user actually touched that control — this is the backend-attached payload, not a UI-interaction log. Don't treat field-presence as proof of a user-initiated choice.

**Known gap:** there is no click/expand event instrumented anywhere in `PROD_SKYFI_DWH` (checked `SEGMENT_PROFILES`/`SKYFI_MOBILE_APP` schemas) for the tasking flow's "Advanced Options" section. `BUTTON_MORE_PRESS`/`BUTTON_MORE_OPTIONS_PRESS` only cover the Saved AOI List "⋯" menu (Download/Delete/Rename), not tasking config. So "do users discover buried provider-specific options" (the open question in [[project_blacksky_provider_integration]]) currently can't be answered from data — it would need new instrumentation.

**Why this matters:** found while scoping what Snowflake could tell us about the BlackSky Day/Night/SWIR placement decision. Last-12-months TASKING sensor counts: DAY 2,957, SAR 540, STEREO 43, THERMAL 2 (out of 3,613 tasking orders vs. 43,844 archive orders) — directional evidence that tasking is low-volume and thermal/night-adjacent capture is barely used today, though that could reflect low visibility rather than low demand.

**How to apply:** for any future provider/capability design question, query `ORDERS.PARAMETERS` directly for real usage patterns rather than assuming Argus's 11 cleaned tables cover it — see [[reference_argus_snowflake_scope]]. If the question hinges on UI discovery/interaction (not just what was ordered), check first whether the click event even exists before trying to pull it.

Related: [[project_blacksky_provider_integration]], [[reference_argus_snowflake_scope]], [[feedback_argus_data_trust]]
