---
name: feedback-figma-fix-the-master-not-just-clones
description: "A bug found on one cloned instance usually lives on the original node being cloned from — patching only the symptom instance guarantees the same bug silently reappears on every future clone; fix the root, then sweep existing clones"
metadata:
  node_type: memory
  type: feedback
  originSessionId: ec752ce6-5df5-4174-a111-5cee44cf9e74
  modified: 2026-11-02T18:31:26.854Z
---

Hit in the Collection Orchestration AOI Management Dashboard build ([[project_collection_orchestration]]): a "Send to Tasking"-style button (`2314:3665`) was built early in the session, deliberately resized small (140×32) for one specific inline context. Later, its label was changed and it was generally cleaned up — but its 32px height was only patched on the handful of *clone instances* it had already produced at the time, never on the original node itself, which kept reporting `Size=md` in its component variant properties while actually measuring 32px (the real `sm` height is 32; real `md` is 40).

Every subsequent turn that needed a new "Apply"/"Add AOI"/"Review Exceptions"-style button cloned from that same original node (`2314:3665`) — because it was the known-good, already-styled reference to copy from — and silently inherited the same wrong height. By the time this was caught, **13 separate button instances across 5 different frames** had the bug, all descended from the one unfixed root.

**How to apply**: when a visual bug is found on a cloned/duplicated instance, before fixing just that instance, check whether the bug also exists on whatever node it was cloned from (or whatever "known good" reference node keeps getting cloned from in this session). If the root has the bug too:
1. Fix the root node itself first.
2. Then sweep every other instance in the file that shares the same defect signature (e.g. "any `Buttons/Button` instance with `Size=md` whose actual height isn't 40") rather than assuming the one instance you noticed is the only casualty — a single recursive walk over the relevant page/section catching the same mismatch is cheap and found 12 more instances the user hadn't flagged yet.
3. Going forward, treat any node that's been cloned from repeatedly across a session as a de facto shared component — a lingering bug on it is a multiplier, not a one-off.

Related: [[feedback_figma_clone_drops_text_property_refs]] (a different clone-propagation failure mode — properties not carrying over at all, rather than a bug carrying over too well).
