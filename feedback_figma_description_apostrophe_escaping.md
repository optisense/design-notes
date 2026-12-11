---
name: feedback-figma-description-apostrophe-escaping
description: "Figma Plugin API gotcha — setting node.description to a string containing an apostrophe stores the literal HTML entity &#39; instead of an apostrophe character"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 4af29214-9245-414f-9677-ec607cad2f51
  modified: 2026-10-23T13:56:56.846Z
---

Found while writing one-sentence component descriptions on `Forms/Segmented Control` and `Forms/Segmented Control Item` during the Style=Inverted build (see [[project_segmented_control_stroke_debate]]). Setting `component.description = "...Control's Style..."` (a literal apostrophe in the JS string, not an escaped HTML entity) resulted in the node's stored `.description` reading back as `"...Control&#39;s Style..."` — confirmed by reading the value back directly, not a one-off display artifact in a tool's JSON output.

**Fix applied**: rewrote both descriptions to avoid apostrophes/contractions entirely (e.g. "the parent Segmented Control Style" instead of "the parent Segmented Control's Style") rather than fight the escaping.

**How to apply**: when writing a `description` on a COMPONENT/COMPONENT_SET via the Plugin API (the field the pre-publish checklist and AI tooling both read, per [[reference_skyfi_design_process]]), avoid apostrophes in the string, or explicitly verify the stored value after writing it — don't assume the string you set is the string that lands. Haven't yet tested whether other HTML-sensitive characters (`&`, `<`, `>`, quotes) hit the same escaping; treat those as suspect too until checked.
