---
name: feedback-figma-same-script-stale-reads
description: "Reading a node's computed layout property (height/width) right after changing its sizing mode in the SAME use_figma script returns a stale pre-recompute value — always verify sizing-mode fixes with a separate later tool call, not an immediate same-script read"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 7e61aef9-f02d-470d-8fe3-18a58e13a794
  modified: 2026-11-09T18:59:56.906Z
---

Hit while building the "Top priority"/"Surface Reflectance" rows in [[project_order_cart_receipt_audit]]: set `primaryAxisSizingMode`/`counterAxisSizingMode = 'AUTO'` on a chain of 3 nested frames after adding new conditionally-visible content, then read `.height` on them **within that same script** — got back stale values (e.g. `125` when the real recomputed height should have been `185` with new content visible). Concluded (wrongly, in the moment) that `AUTO` "wasn't sticking" and worked around it by force-computing the real height from children and `.resize()`-ing to a static number.

**That static-number fix was itself the bug, caught by Jackson one turn later**: a static resize is only correct for one specific content state — every OTHER state (e.g. the default, with the new optional rows hidden) now showed dead space below the real content, since the frame could no longer actually hug.

**Real root cause**: the stale read was a **same-script artifact**, not a real sizing-mode failure. Setting a node's sizing mode to `AUTO` and then reading `.height` back **in a separate, later `use_figma` call** returns the correct, freshly recomputed value every time — confirmed by re-testing the identical nodes split across multiple calls. The Plugin API's synchronous layout pass apparently hasn't finished by the time a same-script read happens, at least for some sizing-mode changes.

**How to apply:**
- Never conclude a sizing-mode property "isn't sticking" from a read in the same script that just changed it. Split the change and the verification read into separate `use_figma` calls (or, better, create a fresh instance and screenshot it in a later call — screenshots always reflect the true rendered state).
- Reach for a static `.resize()` only for a node that is genuinely meant to be a fixed size. If a node needs to represent more than one real content state (e.g. a row that sometimes has extra optional content), it needs working `AUTO`/`HUG` sizing — a baked-in number is only ever correct for one of those states and will show as dead space or clipping in every other state.
- This is the inverse problem from [[feedback_figma_fixed_sizing_reverts]] (where `FIXED` mode silently stops being enforced after unrelated later edits) — that one is about a real mode regression over time; this one is about a same-script read lying about a change that actually took effect correctly. Don't conflate the two, but the shared lesson is the same: don't trust a same-script metadata read as proof of the real rendered state — always re-verify via a screenshot or a separate later call.
