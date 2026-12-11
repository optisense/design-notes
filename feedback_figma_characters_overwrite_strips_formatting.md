---
name: feedback-figma-characters-overwrite-strips-formatting
description: "Setting a Figma TextNode's .characters wholesale flattens per-range styling (bold headers, bullet lists) to one uniform style — edit text with range-based setRangeFontName/setRangeListOptions instead, or restore ranges immediately after."
metadata: 
  node_type: memory
  type: feedback
  originSessionId: ff0e4c76-a3bc-4f0e-aee2-ba858eb63645
  modified: 2026-11-18T17:35:31.691Z
---

Assigning a Figma `TextNode.characters = newString` in one shot (via the Plugin API / `use_figma`) does **not** preserve per-character/per-range style overrides that existed on the old content — it flattens the whole node to a single style (observed: everything became Bold 700, and all `listOptions` reset to `NONE`, wiping bullet-list formatting). This happened concretely on the "Point-Based Tasking — Team Summary" sticky (`428:1264` in the dedicated POI Figma file, see [[project_point_based_tasking]]) — a targeted content edit (fixing a couple of sentences) silently destroyed the sticky's bold section headers and bulleted body lines, which only became visible once screenshotted and compared against what the user expected ("update the sticky as it was before, formatting for font weight and bullets").

**Why it's easy to miss**: the canonical text-edit recipe (load font → await → mutate `.characters` → return IDs) is correct for *content*, but doesn't warn that styling ranges beyond font-loading are also at risk. A screenshot right after any `.characters` overwrite is the only reliable way to catch this — don't assume content-only edits are style-safe just because the right font was loaded first.

**How to apply**: before doing a substring replace on `.characters` for a text node that has header/body/bullet structure (or any mixed styling), either (1) use targeted range APIs (`setRangeFontName`, `setRangeListOptions`, `setRangeFontSize`, etc.) instead of reassigning the whole string, or (2) if a full overwrite is simplest, immediately follow it with a reapplication pass: split by line, identify header lines vs. body lines (e.g. via a known header set), and reapply Bold+no-list to headers and Regular+UNORDERED-list to body lines. Always screenshot after a `.characters` overwrite on any node with mixed formatting to confirm styling survived, not just content.
