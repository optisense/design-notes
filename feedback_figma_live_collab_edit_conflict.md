---
name: feedback-figma-live-collab-edit-conflict
description: "Gotcha: running use_figma script edits on text nodes the user is simultaneously live-editing in the Figma app can capture mid-keystroke/incomplete text"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 70300168-e190-43c9-8c15-5def1fa4cd59
  modified: 2026-10-01T15:40:45.654Z
---

When batch-editing text nodes via `use_figma` across multiple instances, a node's `.characters` can come back different from what was expected moments earlier — not because of a script bug, but because the user is live-editing that same node in the Figma app concurrently. One read mid-batch caught a node's text visibly truncated mid-sentence, then differed again on the very next screenshot a few seconds later.

**Why:** Found 2026-10-01 while fixing sticky-note numbering in the Sub-Organizations file ([[project_rbac_suborgs_figma]]) — ran a batch script to prepend "N. " to several sticky notes; 3 of 7 had content that didn't match what had been written just before, including one caught mid-type. Jackson was actively editing those notes in Figma at the same time the script ran.

**How to apply:** If a batch edit touches text whose content doesn't match the very recent read it was based on, stop and flag it rather than silently proceeding — don't assume it's a script error. Don't keep mutating that same node until the user confirms they're done editing; a script write while someone has the node open for editing risks clobbering keystrokes or landing on a half-typed sentence. Safe to re-verify with a fresh read/screenshot once they say they're done. Related to the destructive-edit caution in [[feedback_figma_destructive_edits]], but this is a concurrency issue, not a structural-read issue.
