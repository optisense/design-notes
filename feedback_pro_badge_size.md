---
name: feedback-pro-badge-size
description: "Pro Badge default size is 36x36 (resize the instance), only go smaller for really small placements"
metadata:
  type: feedback
---

Jackson (12/21): Pro badges should generally be 36x36 unless it is a really small placement.

**Why:** the library `Data Display/Pro Badge` variants are only 20x20 (Small, Medium) and 34x18 (Large pill), so 36x36 is done by resizing the instance. The Archive popover and welcome dialog mockups already did this.

**How to apply:** resize new Pro Badge instances to 36x36 by default; keep ~20px only for tiny inline spots (chips, dense title rows). Related: [[project_pro_gating_pattern_audit]].
