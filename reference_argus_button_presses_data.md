---
name: reference-argus-button-presses-data
description: "BUTTON_PRESSES_CLEAN warehouse table's missing panel/rail surface distinction and the SCREEN_NAME fix"
metadata: 
  node_type: memory
  type: reference
  originSessionId: ee16aade-3e77-4f5e-ba62-ce6cfb04ec14
  modified: 2026-09-01T15:24:27.788Z
---

The cleaned `BUTTON_PRESSES_CLEAN` table (what Argus queries by default) doesn't preserve which UI surface a click came from — e.g. on the Welcome screen, 4 of 14 button IDs are shared between the centered panel ("Start Page") and the icon rail ("Main Navigation"), so those clicks can't be split by surface in the clean table. The **source tables do have this**, via a `SCREEN_NAME` parameter: `Start Page` = panel, `Main Navigation` = rail. See [[project-welcome-screen-analytics]] for the analysis this was discovered during.

**Why:** Paul (data scientist) found this while digging into Welcome-screen navigation analytics and is backfilling `BUTTON_PRESSES_CLEAN` with a `SCREEN_NAME` column so it's queryable directly going forward.

**How to apply:** When asking Argus (or querying `PROD_SKYFI_DWH`) about surface-specific click behavior — panel vs. rail, or any other dual-surface control elsewhere in the product — check whether `BUTTON_PRESSES_CLEAN` has been backfilled with `SCREEN_NAME` yet. If not, fall back to source tables and filter on that parameter.
