---
name: figma-orphaned-main-component-detection
description: "How to spot and fix instances whose main component was deleted: getMainComponentAsync still returns it, so check for a parent chain to a PAGE"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 7bd95ae4-480f-45f3-a0c3-487b504ce9d8
  modified: 2026-12-14T18:50:24.887Z
---

A deleted main component can still resolve through `instance.getMainComponentAsync()` (non-null, `remote:false`, `removed:false`) while having `parent: null`. Figma shows these to reviewers as "Main component > Restore main component" with no "Go to main component". A null-check alone reports 0 missing and misleads.

**Why:** 2026-12-14 Ryan said every Metadata Field in the Mosaic cart card was a "missing component"; my first scan (null mains) found 0 and I almost reported nothing wrong. See [[project_mosaic_cart_card_readiness]].

**How to apply:**
- Detect: for each instance, take its local main and walk `.parent` up; if it never reaches a PAGE, it is orphaned. Also check `getPublishStatusAsync()` and whether `importComponentByKeyAsync(key)` succeeds (it fails for unpublished).
- Fix: `orphan.clone()` then `page.appendChild(clone)` works and keeps props/description/children (new key). Then `swapComponent` every instance to it. Pilot one instance first, snapshot size/sizing/text/icon/props before and after, restore layoutSizing (swap resets it, see [[feedback_figma_swapcomponent_and_slot_gotchas]]).
- Nested instances lazy-load, so the first scan under-counted (116 vs ~132); re-scan until 0 remain on the orphan.
- On 12/14 the same check also flagged other orphaned mains file-wide (Icon Playground/Rowan Updates table pieces, Alerts, My Orders item cards, Archive page); not verified or fixed, out of scope for the mosaic ask.
