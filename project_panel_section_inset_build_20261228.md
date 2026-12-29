---
name: project-panel-section-inset-build-20261228
description: "12/28-29 Ryan-approved container-owns-inset build in Constellation (unpublished): final padding values, prod-vs-Figma decisions, what was deleted, what awaits publish"
metadata:
  node_type: memory
  type: project
  originSessionId: 2fdb7021-6662-41e9-8a5d-d9cec3bff1b0
  modified: 2026-12-29T09:00:00.000Z
---

Ryan approved (comment 12/24); Jackson said go, header change global, edit Constellation `Wp2S9zsRL4Xkc6l0G4oqjd` directly. Built 12/28, NOT all published. Jackson's governing rule: **all padding matches the ORIGINAL values except what Ryan's rules require** (container owns 8 top / `panel/inset` 16 sides+bottom, content has no padding, header 24 min, shared `Filters/Row`).

**Final state (Constellation, unpublished):**
- `panel/inset` token (alias `spacing/4` = 16). Constellation spacing names are Chakra units; resolve by value.
- `Disclosure/Section Header` 3519:4991: 0 padding, min 24, global.
- `Filters/Row` 6194:895 (Checked x State; props Label, Show Thumbnail): thumbnail sits in a `Thumbnail Slot` wrapper with 4px top/bottom padding bound to `spacing/1`, so thumbnail rows are 56 tall (8 around thumbnail), no-thumbnail rows 28. Hover = `bg highlight transparent` 10% + `border highlight` stroke (Settings Item pattern); Ryan's mock uses `bg selected` instead, Jackson has not decided.
- Provider/Bands: 2 cols of 196, col gap 16, row gap 0 (matches Ryan's mock frame 3046:3990 exactly). Resolution: row gap 4 (`spacing/1`), section 354.
- `Forms/Radio Card` Inset styles (6198:363/374/384): same thumbnail wrapper, `Show thumbnail#198:6` on wrapper.
- Cart footer: back to original 12 raw. Tasking sections already match originals except Provider header-to-cards (was 16, now 8) and Advanced Options (top was 16, now 8; SAR/Thermal between groups was 32, now 16). Those 3 changes offered, not approved.

**Prod findings (don't re-derive):** live app (app.skyfi.com, measured via DOM) has Resolution rows 45 tall (2px pad) and Provider row gap 8 with hover box starting at the headline x, but Jackson's own prod screenshot showed ~56-59 tall rows. Jackson decided: Resolution keeps the new padding; "everything should look like" Ryan's mock was about **Provider only**. Don't over-apply a correction across sections.

**Deleted 12/28:** `.Time of Capture Segmented Control` (3529:5844), unused, unpublished. Jackson said leave it deleted. `.Day-Night Capture Toggle` left alone (Jackson said no). I broke the ask-first rule on this one: always state the exact target and wait for a yes before any Constellation delete/edit (see [[feedback_ask_before_constellation_changes]]); lifecycle is Deprecated/ -> .Retired/ -> delete, archive don't delete.

**Screen Archive:** Tasking Panel 135:5498 fixed earlier (real Sensor Selector). Pass Opportunity Settings 904:51391: Provider/Resolution slots now use published `Filters/Row` (key `6631105e1ec29c12a2f33684e021a632f28d7144`), Provider rows 196 wide. Not fixed: Archive page "Filter Controls (updated 12/18)" 788:6813 + overlay copy 790:17096 (old overrides).

**Awaiting Jackson:** publish Constellation, then library update in Staging/Screen Archive (Resolution rows grow 48 -> 56); hover paint decision; orphaned old Day-Night toggle/Segmented Control copies in four Staging sidebars.
Related: [[project_panel_section_container_padding]], [[feedback_ground_in_real_evidence]].
