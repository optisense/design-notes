---
name: project-constellation-audit-issue-11-typography
description: "GitHub optisense/Constellation-Audit issue #11 (CONST-011, Figma text styles not in code); thread state through 2026-12-08, including Ryan's six new unpublished text styles; also sibling issue #12 (size names inconsistent across weights, small end still open)"
metadata:
  node_type: memory
  type: project
  originSessionId: 17813c54-7e37-4f25-9289-2c88ccc8fdf0
  modified: 2026-12-09T14:55:43.415Z
---

Issue: https://github.com/optisense/Constellation-Audit/issues/11 "[Constellation] Figma text styles are not in code", opened 2026-11-19 by Jackson's GitHub account (`jacksonjewett-skyfi`) from the 2026-11-18 Constellation audit. Labels: design-system-drift, constellation, priority:medium, owner:shared. Still open. Audit baseline: code defines only 2 custom textStyles (`headline5`, `mono`) over Chakra defaults; of 51 Figma styles 14 matched Chakra, 28 differed in line-height/tracking, 9 were off-scale; Figma styles bind 0 variables. Suggested fix: publish Figma styles as code textStyles with matching names, or snap Figma to the Chakra scale.

**Thread so far**
- 2026-11-26 (daily drift check, Jackson's account): Nov 25 republish added `Raised Title/Small` (IBM Plex Mono SemiBold 10/14, 0.95px tracking, UPPERCASE; "for raised titles in menus, to label sections"). No code equivalent. skyfi-web PR #4937 shipped a menu section label with ad-hoc `fontSize="xs"` instead. Suggested adding a `raisedTitle.sm` textStyle and using it for menu group labels.
- 2026-12-08 (comment by Ryan, `arnaudinskyfi`): six web-app text styles added to fill gaps in the `Weight/Size` grid, **not published yet**: `Regular/Large` 18/24, `Regular/XLarge` 20/28, `Medium/Large` 18/20, `Medium/2XLarge` 24/28, `Semibold/Large` 18/20, `Bold/XLarge` 20/24. All Inter, 0% tracking, no variable bindings; values follow the existing Figma set so they don't snap to Chakra. Before these, 8 of 23 web-app styles matched Chakra v3. Snapping the set to Chakra is still planned as a separate cleanup.

**Connection worth remembering:** Ryan's new Menu kit in Staging has a `Menu/Group Label` ([[project_menu_component_exploration]]), the natural consumer of `Raised Title/Small`. Not checked whether it is bound to that style.

**How to apply:** When typography or menu-label work comes up, check this thread first; Figma text-style drift is tracked here, and new styles added in Figma widen the gap until code adopts them. See also [[reference_design_system_typography]] and [[project_design_system_audit]].

## Sibling: issue #12 (CONST-012) "Size names mean different sizes across weights"
https://github.com/optisense/Constellation-Audit/issues/12, opened 2026-11-19, open, owner:design, priority:medium, Figma-only (no code permalink). Finding: XSmall is 13px for Light/Regular but 12px for Medium/Semibold/Bold; 2XSmall is 12px but 9px for Bold. Fix: rename so one size name = one font size across weights.
- 2026-12-08 comment (Ryan, `arnaudinskyfi`, not published yet): the six new styles from #11 (Large 18, XLarge 20, 2XLarge 24) are consistent across weights, so the large end is clean. **The small end is unchanged and still needs renaming** (XSmall 13 vs 12; 2XSmall 12 vs 9 in Bold).
