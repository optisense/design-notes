---
name: feedback-figma-cross-file-library-import-caching
description: "Figma gotcha: importComponentByKeyAsync can silently return a stale cached shadow copy even after the source library republishes and the consuming file 'accepts updates' — plus createSlot() defaults to a visible white fill"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: d5ce7d0d-a281-462d-9758-810c9bba02d0
  modified: 2026-11-30T14:04:01.666Z
---

**Cross-file library imports can get stuck on a stale cached copy, with no reliable signal that it's stale.** Found while fixing the universal Table primitive (`[[project_table_primitive_build]]`) and applying it to Mosaicing's list view (`[[project_mosaic_ordering_prd]]`), 2026-11-25: a structural fix made to a component's master in one file (adding a real `SLOT` where a `.clone()` had silently downgraded it to a plain `FRAME` — see below) did not reach a file that had already imported that component by key, even after: republishing the source library (confirmed via its own Publish dialog showing "everything already published"), reloading the consuming file, and checking for an "Update" badge in its Assets → Libraries panel (none appeared — Figma believed it had nothing to update). Calling `importComponentByKeyAsync` again in the consuming file kept returning the exact same stale local shadow-copy node ID every time.

**Why:** `importComponentByKeyAsync` appears to return-or-create a local shadow copy of the component keyed to that file; once created, re-calling it does not force a fresh pull from the library — only Figma's own "accept library update" flow does that, and that flow didn't fire here (likely because Figma's diffing didn't recognize the FRAME→SLOT structural change as something to flag, as opposed to ordinary property edits like color/padding, which propagated fine same-file).

**How to apply:** when a master-level fix doesn't appear to propagate to an already-placed instance in another file, despite republishing and reloading:
1. Confirm the master truly has the fix (read it directly in the source file — don't trust the cross-file import).
2. Try `figma.notify`-style user prompts: ask the person to explicitly check for and click an "Update" button in Assets → Libraries, not just reload.
3. If it still doesn't propagate, don't keep retrying the same import call — apply the fix directly as a per-instance override on the already-placed nodes (works regardless of sync state) and treat the master fix as "correct for future instances only" until the sync resolves itself. This happened repeatedly in the same session for different properties (slot structure, text sizing mode, row padding) — each had to be independently re-applied as an instance-level patch.
4. Same-file master edits (editing a component and an instance of it that live in the *same* document) propagated instantly and reliably every time — this caching issue is specifically a cross-file phenomenon.

**Separate but related gotcha, same session: `component.createSlot()` defaults the new slot to a visible solid white fill.** Not obvious from the API — a freshly created `SLOT` node isn't transparent by default the way a plain frame built with `fills: []` would be. If you don't explicitly clear `slot.fills = []` right after `createSlot()`, every instance gets an opaque white box wherever that slot sits empty or has content with gaps. This went unnoticed for hours (the slot was also broken structurally from the clone bug above, so the white fill wasn't visible until *that* was separately fixed) — worth clearing fills immediately as a standing habit whenever calling `createSlot()`.
