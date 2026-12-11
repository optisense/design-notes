---
name: feedback-figma-annotation-plain-language
description: "Jackson wants Figma design-review annotations (sticky notes, callout bubbles, caption lines) written in simple, scannable, low-jargon language, not technical/internal-process prose."
metadata:
  node_type: memory
  type: feedback
  originSessionId: bd75457f-12d8-44f2-84da-2dd6a02247f9
  modified: 2026-11-09T22:01:57.526Z
---

On 2026-11-09, after building out sticky-note explainers and callout bubbles for the point-based tasking provider comparison (see [[project_point_based_tasking]]), Jackson asked to make all the notes simpler and less jargon, easily scannable. The first pass had drifted into wordy, internal-reasoning prose — phrases like "orientation (rotation) is unknown at tasking time, not the size," references to specific meetings ("Ryan's read in the 11/9 sync"), and process asides ("confirm with eng/Yordan before shipping").

**Why**: these annotations are meant to be read at a glance during design review, not parsed like a decision doc. Jargon and meta-references (who said what, when) add cognitive load without adding clarity for someone just trying to understand what a screen shows and why.

**How to apply**: when writing sticky notes or callout bubbles for design-review purposes (using components like the Constellation Library's `Helper/Annotation Bubble` or `Helper/Sticky Note`, both explicitly marked "not product UI"), default to short plain sentences — concrete nouns, no internal jargon, no meeting/person references, one idea per line. Save the fuller rationale (who decided what, which meeting, open questions) for chat/Slack summaries or memory, not the canvas itself. If a note needs a caveat like "number unconfirmed," say it plainly ("size TBD") rather than explaining the provenance of the uncertainty.
