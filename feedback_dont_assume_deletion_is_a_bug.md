---
name: feedback-dont-assume-deletion-is-a-bug
description: "When content vanishes after a user edit, ask before rebuilding it — don't assume it's a Figma bug and restore it"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: a7e5a1c3-6994-494d-9a95-30f2e4edc027
  modified: 2026-11-06T21:17:54.330Z
---

When a node/element disappears from a file after the user has been actively editing it live (or after telling you they deleted something), don't default to "this must be a flaky Figma bug" and rebuild it. Ask, or take the user's own stated intent at face value.

**Why:** In the Rowan home-screen sidebar work (2026-11), a "Rowan Memory" footer label kept vanishing between edits. Jackson had explicitly told Claude "I deleted rowan memory do not bring back icon only" — a clear statement that the deletion was intentional. Claude still rebuilt it a second time anyway, attributing it to known Figma text-node flakiness, and had to be corrected a second time with visible frustration ("stop bringing it back").

**How to apply:** Live-collaboration files change out from under a session constantly — the default read on "something I built is now missing" should be "the user probably removed it on purpose," not "the tool glitched," especially once the user has said anything about deleting it. If a node goes missing with no stated cause, it's fine to ask ("did you remove X, or should I restore it?") — but once the user has stated they deleted something, treat that as final and stop re-adding it, even if it reappears or looks like an accident on a later read.
