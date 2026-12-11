---
name: feedback-border-token-contrast
description: "border/border token is only ~9% contrast on white and reads as 'no stroke' at normal zoom — don't trust pixel-level verification alone, check perceived contrast too"
metadata:
  node_type: memory
  type: feedback
  originSessionId: a4a25bd0-dfec-463f-b807-703748f0533e
  modified: 2026-10-01T20:11:55.947Z
---

`border/border` (Constellation semantic token, resolves to #E4E4E7 on a white panel background) is only ~9% luminance contrast — a real, correctly-bound stroke renders at the exact same pixel values everywhere it's used, but reads as "no stroke at all" at normal Figma zoom levels. Confirmed via pixel-sampling two different components (`Forms/Checkbox Card` Selected=False and the Image Type Filter's SAR/Stereo/Thermal cards) — identical darkest pixel value (231,231,234) in both, yet one looked fine zoomed-in and the other looked invisible depending on surrounding contrast/zoom.

**Why:** Jackson reported "the deselected variant has no stroke" — initial instinct was to treat this as a broken variable binding or rendering bug (matches the history of real Figma instance-instability bugs in this project). Spent real effort chasing clipping/mode-override/instance-corruption theories before pixel-sampling both contexts and finding they were identical. The actual issue was design, not a bug: the token itself is too low-contrast to read as a visible border at typical zoom.

**How to apply:** Before assuming "no stroke" is a technical bug (clipping, hidden-child-drop, stale instance, mode override — see [[project_design_system_audit]] and [[feedback_figma_hidden_unlinked_child_drop]] for those failure classes), pixel-sample the rendered PNG directly (don't just eyeball a zoomed screenshot — LANCZOS resampling can make a 1px line look very different across two images even when the underlying pixels are identical). If the pixels match a known-working instance elsewhere, the fix is a token swap to a more visible neutral — `border/border emphasized` (#D4D4D8) is one step up from `border/border` (#E4E4E7) in the same semantic scale and was the fix used for `Forms/Checkbox Card`'s `Selected=False` variant on 2026-10-01. `border/border muted` (#F4F4F5) and `border/border subtle` (#FAFAFA) are both *lighter* than default, not darker — don't reach for those if the complaint is "too faint."
