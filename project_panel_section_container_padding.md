---
name: panel-section-container-padding
description: "12/21 exploration of Ryan's idea: Panel Section container owns inset via one variable, content components zero padding; Staging frames built, note drafted for Ryan, awaiting his answer"
metadata:
  node_type: memory
  type: project
  originSessionId: f8be43f4-4500-47ba-b9a2-f045bc6b2925
  modified: 2026-12-21T16:21:53.455Z
---

**Trigger (Figma comment on Filters, 12/18 thread):** Ryan suggested no padding on components/content, with container components owning padding (Left Panel 0 > Panel Section 8/12/16 > Panel Content 0), so one variable or mode swap adjusts everything. Extends [[project_constellation_filters_change_list]] (header 12 sides vs content 16, raw 10px header).

**Built 2026-12-21 in Staging (fileKey `DeV14owQKvNZY4rz0tRkCo`), Archive page `230:6649`, new frames, nothing in Constellation touched:**
- `2956:1511` Filters-only version: A today / B container owns inset / C Compact mode.
- `2958:2928` tasking-sidebar version (stacked white cards on gray canvas, Capture Attempts + Resolution + Filters/Provider + Bands): A/B/C. Link: https://www.figma.com/design/DeV14owQKvNZY4rz0tRkCo/?node-id=2958-2928
- Local Staging variable collection "Panel Inset (explore)": `panel/inset` (GAP scope) Comfortable 16 / Compact 12. Panel Section is plain frames, not yet a component.

**Findings:**
- Published section components (Tasking/Capture Attempts, Tasking/Resolution, Filters/Provider, Bands) draw their own root fill (`bg panel`) and top/bottom `border/border`. Under a padded container that border is inset and doubles up, so the container must own fill and dividers; content components lose both. Breaking for anyone using them raw (e.g. Tasking Pass Opportunity Settings).
- Same Section Header (10/12/10/12 raw) is used in Tasking and Filters, so one fix covers both. Slots, Tabs frame carry 0/16 side padding, roots carry 0/0/16/0 and gap 8; zeroing them required FILL width on header or it clips the info icon.
- Rows with hover/selected states are surfaces and keep their own padding (live Resolution: selected card edge on header edge, checkbox ~15px inside). Provider/Bands are plain checkboxes at 16, so checkboxes misalign across sections.
- Screenshots via get_screenshot can be stale after edits; re-verify with a property readback or a fresh node.

**Research:** "components own inset, parent owns gaps" is well supported (Carbon Stack, Canva, Daffodil, Margin Considered Harmful). No source found documenting hover/selected background alignment with a section header (Primer, Chakra, Atlassian pages were silent/unreadable). Row-alignment recommendation is judgment, not best practice.

**Recommendation sent to Ryan (draft, Jackson posting himself):** content has no padding/fill/border; anything with a hover/selected surface keeps its padding; put all Filters rows on one row component so they indent the same (costs ~15px) instead of bleeding hover into the gutter. Shortened version written for a Figma comment.

**Open:** Ryan's answer; header vertical padding (0 in mock, mirrors code 8 top + 8 gap); gap vs divider between sections (tasking = 16px gray gap + borders, Archive filters = dividers only); last-section border; Advanced Options / Preferences accordions (12px headers) not yet in mock; optional frame D comparing surface-aligned vs bleed rows was declined for now. Per [[feedback_ask_before_constellation_changes]], nothing goes to Constellation until Ryan and Jackson approve.
