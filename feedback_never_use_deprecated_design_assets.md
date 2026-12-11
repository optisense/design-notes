---
name: never-use-deprecated-design-assets
description: "Standing rule: never build with Deprecated/, .Retired/, DEPRECATED or LEGACY components, styles or tokens, even when an older memory or search hit points at them; how to check; known deprecated list"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 52d2399d-a073-42bf-8115-dea034a2c242
  modified: 2026-12-09T17:45:39.806Z
---

**Never use a deprecated design-system asset in new work**, and never copy a pattern from a memory note that relies on one. Jackson asked (2026-12-09, after Ryan asked for dated deprecation notices, see [[feedback_deprecation_description_notice]]) that memory not steer me toward deprecated items.

**Why:** memory is a snapshot. Several notes describe components (old `Feedback/Alert`, `Feedback/Inline Alert`, `Deprecated/Input/Input Group (Chakra)`, `Deprecated/Chakra/*` text styles, `theme/brand/bg highlight`) that were later deprecated, and Constellation search results and the CO file can show stale names (see [[project_co_componentization_plan]]).

**How to apply, before using any Constellation component, style or variable:**
1. Treat as off limits anything whose name starts with `Deprecated/`, `.Retired/`, `DEPRECATED`, or contains `LEGACY`, or that lives on the Constellation `Deprecated` page.
2. Read the `description` from `search_design_system` results (or `node.description` in the plugin). If it starts "Deprecated YYYY-MM-DD", use the replacement it names.
3. After importing by key, check `main.parent.name`/`main.name` still is not under `Deprecated/`; CO and other consumer files cache old names.
4. If an older memory says "use X" and X is on this list or fails the checks above, trust the live file and update the memory.
5. Existing instances of deprecated assets are migration debt: swap them when asked, do not add new ones.

**Known deprecated (not exhaustive; verify live):**
- `Deprecated/Feedback/Alert` (old Type/Subtype/Lines) -> `Feedback/Alert`; `Deprecated/Feedback/Inline Alert` -> `Feedback/Alert Inline`; `Deprecated/Feedback/Alert/Base` (the old Alert's layout helper, moved 2026-12-09, key unchanged so the 96 nested instances in the old Alert still work) -> `Feedback/Alert` (all 2026-12-09). Also no toast existed before; use `Feedback/Toast`.
- `Deprecated/Input/Input Group (Chakra)` -> `Input/Input (Chakra)`.
- `Deprecated/Chakra/{Regular,Medium,Bold,...}/{Size}` text styles (2026-10-22) -> plain `{Weight}/{Size}` styles, e.g. Medium/Small.
- `Deprecated/theme/brand/bg highlight` -> `theme/brand/bg selected`.
- `Deprecated/Button/...` (Chakra Button, SkyFi App LEGACY buttons), `Deprecated/Progress Bar` (no replacement yet), `Deprecated/Rowan/Project Card` and `Deprecated/Rowan/Suggestion`, `Deprecated/Archive/Filter...` components.
- Old IONIcon / `Icon/Alert/*` icons: icons must be Lucide (`Icon/Lucide/*`); some older non-deprecated components may still carry IONIcon (known debt, not a pattern to copy).

Related: [[feedback_constellation_publish_workflow]] (lifecycle Deprecated/ -> .Retired/ -> delete), [[reference_skyfi_design_system]], [[reference_design_system_migration_status]].
