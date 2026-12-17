---
name: swap-instances-after-graduation
description: How to repoint consumer-file instances after a Staging->Constellation move; instances may still sit on the old Staging set key
metadata:
  type: feedback
---

After graduating a component, consumer files (e.g. the Mosaic file) can still have instances on the OLD Staging set key even though Constellation has the new one. Scan each page (one page per use_figma call, in parallel), match by `main.parent.key`, `importComponentSetByKeyAsync(newKey)`, then `swapComponent(variant by State)`; re-set layoutSizing FILL/HUG and component props after the swap and log old variant key + props for rollback. Property keys survive a cut/paste move, so values carry over.

**Why:** Mosaic footer graduation 12/16 ([[project_mosaic_footer_component]]); Jackson approved the swap explicitly, and per [[feedback_ask_before_constellation_changes]] still ask before editing Constellation itself.
**How to apply:** use for any future graduation repoint; verify by rescanning for zero old-key instances.
