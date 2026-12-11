---
name: feedback-only-build-whats-in-prod
description: Cart (and Screen Archive) components in Staging: only build features already live in production, not flagged/unshipped ones
metadata:
  type: feedback
---

Jackson (2026-12-11): "do not build anything that hasnt been pushed to prod yet" when completing the Staging Cart/Item set against the codebase.

**Why:** Staging components are meant to mirror shipped behavior (Component library = what the app does); flagged/unreleased features (e.g. `feasibility-enabled`, `web-enable-recurring-orders`, `web-enable-capture-likelihood`, `web-enable-cart-metadata-layout`, `web-enable-cart-item-labels`) may not be live. Related: [[feedback_ground_in_real_evidence]], [[project_screen_archive_completion_priorities]].

**How to apply:** before building a cart/other component feature found in code, verify it is live in prod (check the live app at app.skyfi.com, not just the code or flags). Don't build design-only/flagged-off/unshipped pieces. Mosaic is also unshipped, consistent with the earlier "don't move mosaic until final" rule.

## Live-verified in prod cart (app.skyfi.com/cart, 2026-12-11, Jackson's account, flags are per-user so absence is not proof)
Live: Mapbox AOI map thumbnail + "Revisit AOI" hover; "Selected capture:" heading for passes; Show More (Duration, Sun Elevation, Roll Tilt Angle, Pitch Tilt Angle); Satellite ID; Max Cloud Cover hidden on SAR; Existing Image Resolution reads "61.76cm" (Staging says "61.76cm per pixel"); 3D item has "File format: 3D-TILES" line (not in Staging); analytic attribute line ("Diligence 30m" on Forest Carbon); Forest Carbon + Maritime AIS items have no thumbnail/grid; analytic titles carry " - {area}km²"; Building Detection dependency shown.
Not seen live in this account: feasibility rows, recurrence row, Likelihood of capture, Top priority, Surface Reflectance, SAR/basemap variants beyond SAR new image. Remove confirm dialog not tested.
