---
name: feedback-new-frames-for-iterations
description: "When Jackson asks to try a design iteration, build it as a NEW frame next to the old one; never rework the existing frame in place"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 312addb3-4827-4a96-9ff7-98fae876341e
  modified: 2026-12-07T14:30:32.253Z
---

When iterating on a design, Jackson wants each variation in its own new frame (clone, then modify), with the earlier version left untouched for comparison. He said this directly on the mosaic nesting work ("lets create new frames for these iterations"), and then kept asking for further variants (polished version, connector-rows-expandable, info-only child rows) rather than edits to the originals.

**Why:** he compares options side by side and takes them to Ryan/Yordan/Chris for review, so overwriting a frame loses the option under discussion.

**How to apply:** clone the closest existing frame into a new frame/section placed beside it, add a short plain-language sticky under each option, keep old frames, and name new ones clearly (e.g. "scenes as metadata, collapsed"). Cloning an instance and hiding unwanted layers keeps the component link; detach only when you must add new children (and say so). See [[project_mosaic_nesting_and_interaction_spec]] for the worked example, and [[feedback_figma_instance_append_and_font_load]] for instance limits.
