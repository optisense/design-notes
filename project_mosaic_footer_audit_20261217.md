---
name: mosaic-footer-audit-20261217
description: "12/17 Mosaic file cleanup: scene→image wording, list-screen footers swapped to component and pinned to bottom, footer content audit, open over-limit pricing question"
metadata:
  node_type: memory
  type: project
  originSessionId: 8fd8a9cb-ffa6-4bc5-b61a-27c6fe26987a
  modified: 2026-12-17T18:27:32.027Z
---

Mosaic file 5tKsmmod2xGVm3WYbQKl7s, page "First Pass Flows" (12/17):
- Replaced "scene(s)" with "image(s)" in 8 text layers (footer title, annotations, Team Summary). Jackson's word was "screen" but the real target was "Scenes". I also changed "Five screens" to "Five images" in the Team Summary; offered to revert.
- Screens 03 (6:829) and 05 list hover (126:2154) had old hand-built footer frames. Swapped to `Archive/Mosaic Footer` (State=Default), Scroll area set to FILL so footers sit flush at the panel bottom, fade gradient cloned from card screens. Screen 04 list (43:1020) already used the component but floated; fixed with scroll FILL. Card screens (561:5728, 561:5957, 601:5897) were already correct.
- Content audit fixes: 04 card error footer said 3 images, now 2; provider line "Super High" changed to "Ultra High" on all 6 footers because Vantor rows are 7cm (app labels 7cm Ultra High).
- Open: over-limit footers show $1,641.60 with 116 km² (116% of a 100 km² AOI); 116 km² x $24 would be $2,784. Also a "Vantor · Mar 2" map label vs both rows Feb 27 on 03/05.

**Why:** footers must match each screen's context; old frames weren't the component, so edits to the component never reached them.
**How to apply:** when touching Mosaic screens, check footers are `Archive/Mosaic Footer` instances with title count equal to checked rows. See [[project_mosaic_footer_component]].
