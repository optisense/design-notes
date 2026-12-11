---
name: feedback-figma-flow-audit-accuracy
description: "Jackson disputed the accuracy of a name/structure-based Figma flow audit (duplicates, missing screens, stale labels) without specifying which findings were wrong"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: d711262c-3f70-4ee0-99d8-831c810f1056
  modified: 2026-10-13T16:16:29.233Z
---

A full-flow audit of the Individual-Org file (see [[project_individual_to_org_states]], 2026-10-13 session), built by searching node names/counts across pages via `use_figma` scripts (not by opening/screenshotting every flagged node), got the response "I don't think a lot of these are correct" — with no specifics on which findings were wrong.

**Why to apply caution going forward**: a name-pattern or duplicate-count audit in this file can be technically accurate about what nodes exist while still being wrong about what matters — e.g. a node that exists under an old/duplicate ID might already be deprecated in Jackson's head, a "duplicate" might be a deliberate before/after pair he's using for comparison, or a "missing" screen might live somewhere the name search didn't catch (different naming convention, inside a component, on a page not searched). This file in particular has a documented history of screens mysteriously vanishing and reappearing under new IDs ([[project_individual_to_org_transition]]), which makes name-based existence claims especially fragile here.

**How to apply**: treat a broad structural audit in this file as a draft/starting point to confirm with Jackson line-by-line, not a finished deliverable — screenshot (not just name-match) each flagged item before asserting it's missing/stale/duplicated, and when in doubt ask which specific findings landed wrong rather than re-running the same kind of audit again. Related: [[feedback_ground_in_real_evidence]] (pull real content before claiming something is true), [[feedback_claude_background_audits]] (Jackson does value hand-off-able audits generally — the issue here is accuracy, not the audit format itself).
