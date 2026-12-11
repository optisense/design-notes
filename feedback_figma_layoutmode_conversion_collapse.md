---
name: feedback-figma-layoutmode-conversion-collapse
description: "Setting layoutMode on a previously-fixed-size frame auto-shrinks it to hug its content immediately, before a later primaryAxisSizingMode/counterAxisSizingMode='FIXED' assignment takes effect — the FIXED call just locks in the already-collapsed size"
metadata:
  node_type: memory
  type: feedback
  originSessionId: ff1b1f76-a33a-4a62-bbe9-19ad90390e65
  modified: 2026-10-27T13:46:30.148Z
---

Hit while fixing Ryan's Icon Button feedback in Staging ([[project_icon_button_fixes]]): converted every variant from manual/absolute icon positioning to centered auto-layout for resize robustness — `comp.layoutMode = 'HORIZONTAL'` then `comp.primaryAxisSizingMode = 'FIXED'`, `comp.counterAxisSizingMode = 'FIXED'`, in that order, on frames that already had an explicit fixed width/height (32×32 `sm` buttons).

**What actually happened:** the moment `layoutMode` was set, Figma immediately auto-hugged the primary axis (width, for `HORIZONTAL`) to fit the existing child content — shrinking the 32px-wide `sm` buttons down to ~16-18px (just enough to fit the ~12-15px icon). The *next* line, setting `primaryAxisSizingMode = 'FIXED'`, did not restore the original 32px — it simply locked in whatever width the frame had already collapsed to. Height (the counter axis) happened to survive unaffected in this case, producing visibly distorted 16×32 "pill" buttons instead of 32×32 squares/circles.

This went undetected for two reasons: it's silent (no error, no warning), and the `md`-size variants in the same batch were *not* visibly broken — but only because a separate, unrelated step in the same fix explicitly called `resize(40, 40)` on every `md` variant afterward anyway, which overwrote the collapse by coincidence. The `sm` variants had no such follow-up resize call, so the damage was never caught until Jackson spotted it visually in a screenshot and asked directly.

**A metadata-only post-fix check missed it too**: a first anomaly scan checked every child/vector's own width:height ratio recursively but explicitly skipped the top-level `COMPONENT` node itself (`if (node.type !== 'COMPONENT')` guard, intended to avoid redundant checks) — so the actual distorted dimension, which was on the component frame itself, was never inspected. The bug was only found on a second pass that explicitly read `comp.width`/`comp.height` for every top-level variant, not just its descendants.

**How to apply:** whenever converting an existing fixed-size frame to auto-layout (not building one fresh), always call `.resize(width, height)` with the frame's *intended* final size as the last step, after `layoutMode` and both `*AxisSizingMode` properties are set — never assume setting `primaryAxisSizingMode`/`counterAxisSizingMode = 'FIXED'` alone restores or preserves a pre-existing size once `layoutMode` has already triggered an auto-hug. This is a different failure mode than [[feedback_figma_fixed_sizing_reverts]] (which is about FIXED silently drifting later from unrelated edits) — this one is a one-time collapse at the moment of conversion. Also: when auditing a batch of components for size regressions, always check each top-level component/frame's own `width`/`height` directly, not just its descendants' — a recursive child-only scan can walk right past the exact node that's actually broken.
