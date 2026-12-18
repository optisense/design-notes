---
name: figma-swapcomponent-and-slot-gotchas
description: "Gotchas from the Dec 7 table swap: swapComponent resets FIXED sizing, nested IDs change, fresh clones lazy-load slot content, duplicate slot property names block publishing, library checks"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 2853a05d-41bf-4266-bff1-f1d99e5eb885
  modified: 2026-12-18T18:45:19.872Z
---

Learned 2026-12-07 swapping ~1,500 table instances in the Mosaic file to new library components ([[project_data_table_graduation_20261207]]).

- **`instance.swapComponent()` resets instance-level FIXED sizing to HUG.** Checkbox cells had FIXED 36px height; after the swap they were 32px and every row got 3px shorter. Record sizing (and layoutPositioning/x/y for absolute overlays) before swapping and restore after.
- **Node IDs under a swapped parent change.** Recording by node ID and restoring later silently missed almost everything. Record by tree-order index per kind and re-scan after each phase.
- **Swap bottom-up and re-scan each phase:** cells, then rows, then highlight, then the shell. Stale references to children error with "node does not exist".
- **Fresh clones and just-swapped parents lazy-load slot content.** `findAllWithCriteria` can return only the shell until you touch it twice with a short wait. Wait about 300-400ms and scan twice before restoring; a restore that ran before this reported 0 cells and looked like data loss when it wasn't (verify state with a separate read before panicking).
- **Test on a clone first.** Swap a clone of the smallest frame, compare row/cell sizes numerically plus `get_screenshot`; `node.screenshot()` inside use_figma returned nothing here.
- **Duplicate slot property names block publishing.** A component set with two SLOT properties both named `Content` (one per Size variant) never appeared in the publish dialog and the publish said "no updates"; the error showed only as "conflicting property names" once a fresh copy was published. Fix: set the second variant's slot `componentPropertyReferences = { slotContentId: <keepKey> }`, then `set.deleteComponentProperty(<dupKey>)`.
- **"Invalid assets" on publish (12/18):** `Cart/Item` had a SLOT property (`Images`) with no SLOT node in any variant (frame had replaced the slot) plus a TEXT prop (`Image Summary`) bound to nothing. Deleted both with `set.deleteComponentProperty(key)`; publish then worked. Diagnostic: per set, list property defs not referenced by any variant node (skip nodes inside nested instances), dangling refs, duplicate base names, duplicate slot names. A property can look dead but still work, so test on a temp instance first (Image Count worked, Image Summary didn't).
- **Check publish state from the API:** a key that fails `figma.importComponentSetByKeyAsync` in another file is unpublished. `search_design_system` lags a few minutes behind; use the import probe as the decisive test. Published asset IDs from search are not local node IDs, so find masters by name/key on the page.
- **Rate limits:** parallel use_figma calls across two pages hit "Rate limit exceeded" once; a single retry worked.

**Why:** these cost several rounds on the Mosaic swap.

**How to apply:** before any bulk swap or library migration, run the clone test and record by position; before a publish that "does nothing", check for duplicate property names. Related: [[feedback_figma_moved_button_stale_layout]], [[feedback_figma_cross_file_library_import_caching]].
