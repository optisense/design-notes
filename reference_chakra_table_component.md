---
name: reference-chakra-table-component
description: "Official Chakra UI Table component API/behavior (Jackson pasted the docs directly) — structure, props, and patterns relevant to the [[project_table_primitive_build]] work"
metadata: 
  node_type: memory
  type: reference
  originSessionId: a4a25bd0-dfec-463f-b807-703748f0533e
  modified: 2026-09-21T20:30:31.880Z
---

Source: Chakra UI docs, `docs/components/table` (pasted directly by Jackson on 2026-09-21, not just a link). Relevant background for [[project_table_primitive_build]] — SkyFi's design system already uses real Chakra components (`Chakra Tag` is used throughout the Opportunity Set table work), so this is the actual upstream API/behavior the internal `❖ Table` primitive sits alongside, not just generic inspiration.

## Component structure
`Table.Root` > `Table.Caption` (optional, `captionSide="top"|"bottom"`) + `Table.ColumnGroup` (optional, `Table.Column` children with `htmlWidth` — the *only* prop that works on `Table.Column`) + `Table.Header` > `Table.Row` > `Table.ColumnHeader`, and `Table.Body`/`Table.Footer` > `Table.Row` > `Table.Cell`.

## Root props
`colorPalette` (default `gray`), `variant` (`line` default | `outline`), `size` (`sm` | `md` | `lg`, default `md`), `native` (bool — renders real `<thead>/<tbody>/<tr>/<td>/<th>` instead of styled components, explicitly for perf on large tables by dropping runtime styling/React Context overhead), `interactive` (bool — hover-highlights rows), `stickyHeader` (bool), `striped` (bool — zebra stripes), `showColumnBorder` (bool — adds borders between columns, i.e. Chakra's own built-in equivalent of a "divider" concept, but column-separator not row-separator).

## Patterns directly relevant to this project's own work
- **Horizontal overflow**: Chakra's own answer is `Table.ScrollArea` (a plain scrollable wrapper, `maxW`/`borderWidth` props) wrapping `Table.Root`, with columns given a `minW` to force overflow. **Chakra ships no fade/vignette or scroll-chevron affordance out of the box** — that's a real gap our primitive's `Trailing`/`Leading Overflow Fade` + chevron `Icon Button` fills, not something we copied from Chakra. Worth citing this distinction if anyone asks whether the fade/chevron affordance is "standard Chakra behavior" — it isn't; it's a SkyFi-specific enhancement layered on top of the same underlying scroll-overflow problem.
- **Sticky columns**: not a prop — Chakra's own recipe uses a manual `data-sticky="start"|"end"` attribute plus hand-written CSS (`position: sticky`, a `::after` pseudo-element for the edge shadow) applied via the `css` prop on `Table.Root`. Directly analogous to (and could inform) any future "pin a column" feature on `❖ Table (Row-Based)`, if that's ever requested — Chakra's own answer isn't a built-in toggle either, it's a documented manual pattern.
- **Sticky header + sticky column together**: needs the header row's `z-index` raised above the sticky column's, and a `box-shadow` on `thead tr` for the header's own bottom edge — a real combined-case gotcha Chakra's own docs call out explicitly, worth remembering if our primitive ever needs both at once.
- **Row selection**: `data-selected` attribute on `Table.Row` (driven by external state, e.g. a `Checkbox` in the first cell) rather than a built-in `selected` prop — matches the general Chakra philosophy of exposing data-attributes for state rather than baking every state into a component prop. Loosely parallels our own `Hover#106:0`/`Selected#106:6` boolean component properties on `❖ Table Cell`, though ours are per-cell Figma properties, not a single per-row DOM attribute.
- **Pagination**: composed externally via a separate `Pagination.Root`/`Pagination.Items` component, not a `Table` prop — pagination is not a table concern in Chakra's model, it's a sibling component that happens to control what data gets passed into the table.
- **Column-width distribution**: `Table.ColumnGroup`/`Table.Column` (`htmlWidth` only) maps to native `<colgroup>` — conceptually the closest Chakra equivalent to our own per-column `FLOAT` variable width-binding approach, though Chakra's version is a static HTML sizing hint, not a live, shared, two-way-bound value the way our Figma variable approach is.

## How to apply
Reference this when a naming, prop, or behavior question comes up for `❖ Table (Row-Based)` and it's worth checking "what does real Chakra do here" first — e.g. if striping, size variants (`sm`/`md`/`lg`), or an `outline` vs `line` divider-variant naming convention are ever proposed for the primitive, these are the real upstream names/values already in use elsewhere in the SkyFi stack via `Chakra Tag`, so matching them (rather than inventing parallel terminology) would keep the primitive consistent with the library the rest of the product is actually built on.
