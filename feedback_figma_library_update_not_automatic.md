---
name: feedback-figma-library-update-not-automatic
description: Publishing Constellation does not change consumer files until someone accepts the library update there; verify instance children before assuming a change landed
metadata:
  node_type: memory
  type: feedback
  originSessionId: 98585351-da83-48ca-9888-a6146b07e1c3
  modified: 2026-12-16T14:21:49.266Z
---

On 12/15, after Jackson published Constellation, the Mosaic file (`5tKsmmod2xGVm3WYbQKl7s`) still showed the old table: Default row instances had only a `Cells` child while the published row had `Zebra Fill`, `Divider`, `Cells`. Instance main component keys matched, so it was a pending library update, not a swap problem. Jackson had to open Assets > Libraries > Update in the Mosaic file; I can't accept updates through the API.

**Why:** "the designs don't look updated" after a publish is almost always a pending library update in the consumer file, not a bug in the component.

**How to apply:** after any Constellation publish, ask Jackson to Update the library in each consumer file (Mosaic, CO, etc.) before auditing. To confirm it landed, read an instance's child names or a property that only exists in the new version (e.g. `Divider#5613:0`, a `Top Highlight` child). Also: `node.screenshot()` and `get_screenshot` lag edits made in the same call, so take verification screenshots in a separate call. And a state change via `setProperties({State})` invalidates slot references; re-fetch the row by id afterward. Related: [[project_data_table_ryan_feedback_20261214]], [[feedback_constellation_publish_workflow]].
