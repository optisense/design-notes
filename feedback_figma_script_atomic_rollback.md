---
name: feedback-figma-script-atomic-rollback
description: A use_figma script that throws partway through rolls back EVERY change it made, not just the failing line — confirmed repeatedly by re-reading state after an error
metadata:
  node_type: memory
  type: feedback
  originSessionId: 0aed5294-33ea-4e25-95b0-9d47d5fbc696
  modified: 2026-11-04T14:57:31.117Z
---

Hit repeatedly while building the Collection Orchestration click-through journey ([[project_collection_orchestration]]) — a script that did several real mutations (e.g. `setProperties` on two radio controls, then an unrelated `.characters =` write on a third node) threw on the last line (`Cannot set property 'characters' of null`, or a font-loading error), and re-reading the affected nodes afterward showed **all the earlier successful-looking mutations had reverted too** — not just the one that threw.

**Why this matters**: a `use_figma` script call is effectively one atomic transaction. If any statement in it throws, nothing in that call persists — even work that executed cleanly before the throw. This is easy to miss because the tool result for the failing call only reports the one error; there's no indication the earlier lines' effects were undone.

**How to apply**:
- Never assume partial success from a script that errored, even if earlier `return` debugging or prior lines looked like they'd apply cleanly — always re-read the actual node state after any script throws, before deciding what still needs doing.
- When a script mixes several independent mutations with real risk of one failing (unfamiliar component property names, text/font operations, node lookups that might return null), consider whether splitting into separate calls is safer — a failure in a later, riskier step won't silently undo earlier confirmed-good work if they're separate calls.
- This compounds with known font-loading flakiness (see [[feedback_figma_instance_append_and_font_load]]) — a `loadFontAsync`/`.characters =` error deep in a batch can erase unrelated `setProperties` calls earlier in the same batch that had nothing to do with fonts.
