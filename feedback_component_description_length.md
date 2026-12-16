---
name: feedback-component-description-length
description: "Ryan's rule (12/2026): component descriptions are 1-2 sentences plus synonyms; state/variant detail goes on each variant, not the parent"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 98585351-da83-48ca-9888-a6146b07e1c3
  modified: 2026-12-16T14:21:44.451Z
---

Ryan commented on the Mosaic footer in Staging: "The component description is quite long. Current guidance is 1-2 sentences plus synonyms. The variants and states can be described one level down rather than in the parent component wrapper." Main driver: keep context bloat down when agents read the library.

**Why:** agents (and Figma's AI tooling) read component descriptions on every use of Constellation, so long ones cost context everywhere. Extends the ratified naming standard ("what it is, then when to use it, synonyms in the description") in [[reference_design_system_component_naming_standards]].

**How to apply:** parent set description = what it is + when to use it + synonyms, about 300 characters max. Put per-state behavior on each variant COMPONENT's own `description` (e.g. State=Over Limit). No "Text properties" lists, no history. Before publishing any component work, check description length. I broke this myself on 12/15: the published Constellation Data Table Cell (about 1,500 chars) and Row (about 1,100 chars) set descriptions are too long; offered to trim and move state detail to variants. See [[project_mosaic_footer_component]], [[project_data_table_ryan_feedback_20261214]].
