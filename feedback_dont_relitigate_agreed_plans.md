---
name: feedback-dont-relitigate-agreed-plans
description: "Jackson pushes back when Claude reopens a decision already made with Ryan, or proposes manual overrides/toggles where a property fits; check the call notes first"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 75d2b1db-2d82-461f-8833-51fcd3271e62
  modified: 2026-12-15T14:57:17.459Z
---

Don't reopen a decision Jackson already made with Ryan. On 12/14 I offered "move spacing into the cells" after Jackson and Ryan had agreed spacing stays on the row (Cells slot gap, optional cell padding defaulting to 0), and Jackson said "I thought we just talked to ryan about spacing and made a plan." Likewise I proposed a new row-level Fill when the Zebra fill already did that job, and a manual per-instance color override, which Jackson rejected ("I dont want a manual override").

**Why:** Jackson treats call outcomes as settled and wants the design system to be easy to use without remembering overrides; re-litigating wastes his time and weakens his position with Ryan.

**How to apply:** before proposing structural options, re-read the relevant meeting notes or memory for what was already agreed; fit new problems inside that plan. When something needs to be changeable, prefer a token-bound dropdown/variant property over a toggle or a manual override. Bring options that change agreed structure to Ryan as proposals first, not as builds. See [[project_data_table_ryan_feedback_20261214]].
