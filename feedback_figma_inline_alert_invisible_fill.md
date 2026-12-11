---
name: feedback-figma-inline-alert-invisible-fill
description: "The real Feedback/Inline Alert Constellation component has its own background fill toggled invisible by default — only looks correct sitting on a uniform panel background; breaks as a floating/sticky overlay until you turn the fill on and bind it to a real token"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 336d9920-fac6-4165-8e5f-a6db68e0d1b4
  modified: 2026-11-10T21:33:23.670Z
---

> **SUPERSEDED 2026-12-09 (this note is obsolete; the invisible-fill bug belongs to the deprecated component):** the old `Feedback/Alert` (Type/Subtype/Lines/Alignment, `Feedback/Alert/Base` internals, hidden Action slot, "remove a line" gotchas) and `Feedback/Inline Alert` are now `Deprecated/Feedback/Alert` and `Deprecated/Feedback/Inline Alert`. Use the new Chakra 3 sets instead: `Feedback/Alert` (Status x Variant, props Title/Show Description/Description/Closable/Show Action/Action Label), `Feedback/Toast`, `Feedback/Alert Inline`. Anything below that names the old variants or their bugs is history only. See [[project_alerts_toasts_chakra3_alignment]] and [[feedback_never_use_deprecated_design_assets]].

Hit in [[project_mosaic_ordering_prd]] building a sticky compatibility-warning overlay for the mosaic flow.

**The bug:** the real `Feedback/Inline Alert` component (Constellation Library) has its own root frame fill set to `visible: false` — confirmed true even on a long-standing, already-shipped usage (the over-limit warning in the mosaic flow's screen 4), not something introduced by a recent edit. The component only ever *looked* like a solid bordered box because every prior usage happened to sit as a static row on a uniform panel/sidebar background (white or `bg subtle`), so the invisible fill never mattered — there was nothing behind it to reveal.

The moment the same component was reused as a true floating overlay (`layoutPositioning: ABSOLUTE`, pinned to the bottom of a scrollable panel so it sits on top of list content), the bug surfaced immediately: list text and buttons showed straight through the "alert," rendering as confusing overlapping text instead of a clean opaque box.

**Fix applied:** read `fills[0]`, set `visible: true`, and rebind the color to a real semantic token appropriate to the alert's status (used `background/bg error`, componentKey `a51803abfe78438de4f053f94a46bdc26eb9c8f2`, for an Error-status alert) via `figma.variables.setBoundVariableForPaint`. Don't just flip `visible` without rebinding — the paint's existing bound variable was `theme/blue/blue subtle`, mismatched to an Error-styled (red border + red icon) alert, left over from whatever status this instance started as.

**How to apply:** before reusing `Feedback/Inline Alert` (or any alert/toast-style component) as a floating/sticky overlay rather than a static in-flow row, check `fills[0].visible` on an instance first — don't assume a component that "looks fine" in its existing usages has a real opaque background. If it's off, turn it on and bind the color to a token matching the alert's actual status (error/warning/info), not just whatever token was already attached. Worth flagging to the design-system owner since any future sticky/overlay usage of this exact component will hit the same bug until the *master* component's own fill is fixated — fixing it instance-by-instance each time is a trap.
