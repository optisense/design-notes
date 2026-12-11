---
name: feedback-figma-resize-breaks-autolayout-hug
description: "Calling node.resize() directly on an auto-layout frame silently flips its primaryAxisSizingMode (and/or counterAxisSizingMode) from AUTO (hug) to FIXED, even when you only intended a one-off nudge — must explicitly reset the sizing mode back to AUTO afterward"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 4312469b-223a-4154-aec5-a1b61780571e
  modified: 2026-11-05T21:06:21.328Z
---

While debugging a toast component in [[project_collection_orchestration]] whose close icon appeared to be clipped off the edge in `get_screenshot` renders, tried "nudging" the toast frame to force a redraw: `toast.resize(w+1, h); toast.resize(w-1, h);`. This silently changed `toast.primaryAxisSizingMode` from `'AUTO'` (hug-to-content) to `'FIXED'`, locking the frame at whatever width it happened to be mid-edit — which then caused real clipping of trailing children (the close icon) because the frame stopped re-hugging as content changed. A live `use_figma` read of `primaryAxisSizingMode` afterward correctly showed `'FIXED'`, which is what surfaced the bug — the resize had a real, readable side effect, not a caching illusion.

**Why this matters:** `.resize()` is an easy, innocent-looking call to reach for when you want to force Figma to recompute layout, or when you're deliberately widening/narrowing something — but on any auto-layout frame it implicitly commits to FIXED sizing on whichever axis you resized, even if the frame was previously hugging and you have no intention of locking it. This is a *different* mechanism from [[feedback_figma_fixed_sizing_reverts]] (where an already-FIXED frame silently stops being enforced after unrelated edits) — this is the opposite direction: an AUTO/hug frame silently becomes FIXED because of an edit you made directly to it.

**How to apply:**
- Never use `.resize()` on an auto-layout frame as a "force a redraw" trick — it isn't needed for that, and it corrupts the sizing mode as a side effect.
- Any time you intentionally `.resize()` an auto-layout frame's child to change the frame's hugged dimensions (the normal, correct pattern — resize a child, let the parent re-hug), immediately re-read and, if needed, explicitly re-set the parent's `primaryAxisSizingMode`/`counterAxisSizingMode` back to `'AUTO'` afterward if hug behavior is what you actually want, rather than assuming it survived.
- If something that should be auto-hugging looks clipped, oversized, or positioned wrong after a batch of edits, check `primaryAxisSizingMode`/`counterAxisSizingMode` directly before chasing a rendering/caching explanation — it's a cheap, fast check that resolved this exact bug in one line once found.
