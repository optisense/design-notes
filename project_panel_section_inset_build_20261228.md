---
name: project-panel-section-inset-build-20261228
description: "12/28 built Ryan-approved container-owns-inset change directly in Constellation (unpublished): panel/inset token, Section Header global change, Filters/Row set"
metadata:
  node_type: memory
  type: project
  originSessionId: 2fdb7021-6662-41e9-8a5d-d9cec3bff1b0
  modified: 2026-12-28T16:31:04.675Z
---

Ryan approved (comment 12/24) and Jackson said go, header change global, edit Constellation directly (not Staging). Built 12/28 in Constellation `Wp2S9zsRL4Xkc6l0G4oqjd`, NOT published.

- Token: `panel/inset` in Semantic Tokens (alias to the primitive valued 16 = `spacing/4`; scope GAP, all 3 modes, no Compact). Constellation spacing names are Chakra units (`spacing/4` = 16px, `spacing/16` = 64px); resolve by value, not by name.
- `Disclosure/Section Header` (3519:4991): side/vertical padding 0, hug height, min 24. It is not the 44 accordion; no accordion header was touched.
- Filters Provider/Resolution/Bands/Image Type/Cloud Cover/Off-Nadir/Date Range: 8 top, panel/inset sides+bottom, gap 8, slot padding 0.
- New `Filters/Row` set (6194:895, Filters page): Checked x State, Label + Show Thumbnail props. Used in Provider, Bands (2 cols of 196, gap 16) and Resolution (1 col, thumbnails).

**Why:** Ryan's "section owns the inset" riff (Staging Archive page `3046:3990`).
**How to apply:** Still to check before publish: other consumers of the header (Tasking sidebar, Advanced Options accordion at 44), Image Type still uses Checkbox Cards, Filters/Row not yet used in Tasking Resolution. Related: [[feedback_ask_before_constellation_changes]], [[project_panel_section_container_padding]].
