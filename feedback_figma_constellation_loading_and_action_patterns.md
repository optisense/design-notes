---
name: feedback-figma-constellation-loading-and-action-patterns
description: "Real Constellation patterns to reuse instead of inventing new ones: the Feedback/Skeleton component for loading states (not a spinner), the hidden Action slot on Feedback/Alert's OneLine variant for Undo-style actions, and the fixed-size Provider Options Panel rule."
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 8f80b7bf-6ce7-412d-aa1e-0a65aed9502f
  modified: 2026-11-19T21:42:27.371Z
---

Three Constellation facts confirmed during the Collection Orchestration build session (2026-11-18/19), each after Jackson corrected a wrong first attempt — worth checking before building similar UI in any project, not just CO.

**Loading states use `Feedback/Skeleton`, never a spinner.** The component has `Type (Shape)`: Block / Text Lines / Circle, crossed with `Animation`: Shine / Pulse. Real reference instance confirmed live in the file at node `1279:29376` (a Provider Options panel mid-load, in file `VoE2GKSPRffYrw8ZUsF24i`) — shimmer bars for text-like data, a Circle variant for status-dot-like slots. I first built a loading state with the "Inline Progress Spinner" component instead, which Jackson explicitly corrected: "typically this is what we do for loading state" (pointing at the skeleton reference), not a spinner.
**Why:** Jackson pointed at a real, already-shipped-feeling reference in the file rather than describing the rule abstractly — the lesson is to check for an existing loading-state reference in-file before defaulting to a generic spinner.

> **SUPERSEDED 2026-12-09 (do not use as guidance):** the old `Feedback/Alert` (Type/Subtype/Lines/Alignment, `Feedback/Alert/Base` internals, hidden Action slot, "remove a line" gotchas) and `Feedback/Inline Alert` are now `Deprecated/Feedback/Alert` and `Deprecated/Feedback/Inline Alert`. Use the new Chakra 3 sets instead: `Feedback/Alert` (Status x Variant, props Title/Show Description/Description/Closable/Show Action/Action Label), `Feedback/Toast`, `Feedback/Alert Inline`. Anything below that names the old variants or their bugs is history only. See [[project_alerts_toasts_chakra3_alignment]] and [[feedback_never_use_deprecated_design_assets]].

**`Feedback/Alert`'s `OneLine` sub-variant has a hidden `Action` text slot** (visible=false by default, inside `FirstLine`, right-aligned) — this is how "Undo" links get added to a toast without building anything new. The `MultiLine` variant does **not** have this slot. The correct compact one-line success-toast pattern (icon + bold title + right-aligned Undo, ~56px tall) already exists at `VoE2GKSPRffYrw8ZUsF24i` node `3029:47224` (Pier 25 Resolved's "Explanation Section") — clone that node directly rather than rebuilding from a Warning→Success MultiLine variant, which lacks the slot and reads as a different, less polished pattern.
**How to apply:** before building a dismiss/undo-style toast, check whether the alert component already has a dormant Action/Description slot sitting hidden rather than adding a manually-positioned text layer (which also requires detaching the instance to insert).

**Provider Options Panel is a fixed size everywhere (487×936 in CO's case)** — when new content (a banner) needs more vertical room, shrink the content below it (e.g. the provider table) to compensate; never grow the panel, the map column, or the bottom button row. Also match the exact internal spacing rhythm of whatever reference screen you're matching, not just the overall height — e.g. with a compact 56px toast, `tabs` sits at y=146 and the table at y=214/h=189; get this from the real reference screen's measured values, don't eyeball it.
**Why:** I shrunk the table correctly once, but on a second build reused the *original* (uncompacted) internal spacing by mistake, leaving a 50px dead gap before the tabs row. Jackson caught it by comparing layout properties directly against the reference node, not just the rendered screenshot.
**How to apply:** when cloning a panel to reuse its pattern, measure (`x`/`y`/`w`/`h`/`layoutSizingHorizontal` etc.) against the actual reference node you're matching, for every child, not just the outer frame — a visual "looks about right" pass missed this.

See also [[project_collection_orchestration]] for the full build session this came out of.
