---
name: project-mosaic-footer-component
description: "Mosaic/Selection Footer component built in Staging 2026-12-09 from Aspeya's 12/7 feedback; node IDs, design choices, what's left"
metadata:
  type: project
---

Built `Mosaic/Selection Footer` (component set `2365:2745`, Staging file `DeV14owQKvNZY4rz0tRkCo`, page "Cart", unpublished) on 2026-12-09. Variants State=Default / Over Limit / Disabled. Text props: Title, Coverage Percent, Coverage Area, Provider, Separate Price, Mosaic Price. Uses real Constellation tokens/text styles, Buttons/Button (Clear outline sm, CTA solid lg), `Feedback/Alert Inline` (Warning/Outline) for over-limit, CTA at 0.4 opacity when not Default.

Layout per Aspeya 12/7: scenes selected + Clear, area covered, provider, divider, "Scenes bought separately" struck through, big Mosaic price with "Pre-tax", flat-rate copy, CTA. Chose "scenes" over "images" (assumption, not confirmed by Aspeya). Over Limit hides the flat-rate copy (my assumption). Pre-component prototype: footer v2 `1045:9839` in the mosaic file (`5tKsmmod2xGVm3WYbQKl7s`), section `1045:9838`.

**Why:** old footers were cloned per screen and drifted; checked Constellation 12/9, no existing footer fits (Cart/Add to Cart Footer, Cart/Footer, Cart/Price Summary, List Footer all different jobs).

**Not done:** spacing is hardcoded (10/14/16, no semantic spacing tokens found, only primitives); gradient fade left out (per-screen); not published; screens 03/04/05, card-view footers and Incompatible Provider state not yet swapped to instances (needs Staging publish first); Disabled variant meaning assumed. Still open from Aspeya list: loading animation on provider reorder (the Recommends badge is a CO/tasking item, not Mosaics), images/scenes audit elsewhere, CO tooltip + duplicate View Samples. See [[project_aspeya_1on1_20261207]], [[project_mosaic_nesting_and_interaction_spec]], [[feedback_constellation_publish_workflow]].

**Rollout 2026-12-09 (component published, set key `c325e1795dce3b7998fa40f13c8a6713aebee2d1`):** list-view screens 03/04/05 cloned into section `1052:9902` ("Footer component rollout 12/9 (list view)") and swapped there (originals untouched). Swapped in place: card-view footers (now instances `1052:13410`, `1052:13442` over-limit, `1052:13483`) and second screen-03 copy (`1052:13515`). Gradient fade re-added as an absolute sibling in each panel. **Not swapped:** Incompatible Provider footer `87:2041` (1-scene state has a "Select at least 1 more Vantor scene" message and a different coverage line the component has no slot for). Text overrides were carried over from each old footer.

**Drop-in to all screens, 2026-12-09 (Jackson: no new variant, just use the component everywhere):** also swapped Incompatible Provider footer (Disabled variant, `1054:19782`; the "Select at least 1 more Vantor scene" and "You pay once..." messages are now gone, Disabled shows the flat-rate copy) and 9 Sandbox screen copies (instances `1054:19827`...`1054:20110`). Left alone on purpose: 4 Sandbox exploration frames (Type Hierarchy `670:14133`, Covered Together `874:16126`, Covered Flipped `874:16144`, Separate Images Left `874:16163`) and the 3 original list screens 03/04/05 (kept as before/after against the clones in section `1052:9902`). Where an old footer had no "% of AOI" text (1-scene), I derived it from km² on the 100 km² AOI. In every panel the Scroll area was set to FILL height (the taller footer overflowed the Incompatible panel otherwise) and the Gradient re-anchored at footer y - 24.
