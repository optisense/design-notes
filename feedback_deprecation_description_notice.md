---
name: deprecation-description-notice
description: "Ryan's rule: when deprecating a Constellation component or style, put an explicit dated notice in its description so humans and agents don't use it"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 52d2399d-a073-42bf-8115-dea034a2c242
  modified: 2026-12-09T17:44:06.259Z
---

When a component (set) or style moves to Deprecated in the Constellation Library, update its **description** to: `Deprecated YYYY-MM-DD: use <Replacement> instead. Do not use for new work.` Ryan asked for this on 2026-12-09 (Figma comment on the Deprecated/Feedback/Alert section) and asked Jackson to add it to the deprecation checklist/skill. It is the same wording the deprecated text styles already carry ("Deprecated 2026-10-22: use Medium/Small instead. Do not use for new work.").

**Why:** after the move to `Deprecated/`, the old description still read like a live component ("Prominent status message. Use it when..."), so humans and agents (including search_design_system results) could still pick it up. The dated notice makes it unmistakable.

**How to apply:** any time I move something to `Deprecated/` (see [[feedback_constellation_publish_workflow]] lifecycle: Deprecated/ -> .Retired/ -> delete), replace the whole description with the notice, naming the exact replacement by its real component name. For a replacement with a different shape, say so in the publish note. Done on 2026-12-09 for `Deprecated/Feedback/Alert` (-> `Feedback/Alert`) and `Deprecated/Feedback/Inline Alert` (-> `Feedback/Alert Inline`). See [[project_alerts_toasts_chakra3_alignment]].
