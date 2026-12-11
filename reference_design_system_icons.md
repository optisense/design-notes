---
name: reference-design-system-icons
description: "SkyFi Constellation Library icon system — Lucide-based; plus the recurring icon-stroke-scaling bug (K-tool vs resize, stale/double scale factors) and Ryan's formal root-cause writeup"
metadata: 
  node_type: memory
  type: reference
  originSessionId: b9b02b36-af15-43db-9064-4987c3f17ccf
  modified: 2026-11-30T22:30:05.682Z
---

Snapshot of the ❖ Constellation Library (Figma fileKey `Wp2S9zsRL4Xkc6l0G4oqjd`) as of 2026-08-20 — this library is edited frequently, re-verify via `search_design_system` before relying on specifics for implementation. See [[reference-skyfi-design-system]] for query instructions.

## Primary icon set: Lucide
The vast majority of icons are individual components under `Icon/Lucide/{lucide-icon-name}` (one component per icon, named to match the open-source Lucide icon set 1:1 — e.g. `a-arrow-down`, `satellite`, `archive`, `shield-off`, `log-out`, `weight`, `table-properties`, `columns-4`, `type-outline`, `signal-zero`, `spline`, `book-type`, `tag`, `diameter`, `message-square-warning`, `circle-dot-dashed`, `arrow-down-narrow-wide`, `gallery-vertical-end`, `square-user`, `table-rows-split`, `list-ordered`). Most were bulk-imported/updated 2025-09-25, with newer additions since (e.g. `satellite` updated 2026-01-22, `tag` updated 2025-10-28) — this is clearly a living, actively-added-to set, not a one-time import. For any standard UI icon need, check here first before creating something custom.

## Custom / Lucide-style additions
`Icon/Lucide-style Custom/{name}` — hand-made icons styled to match Lucide's visual language for cases Lucide doesn't cover. Confirmed: `Magnifier Widget` (description: "I have no idea what is going on with the vertical mirroring of this, so created two variants that can be swapped" — i.e. a known quirk/workaround, pick the variant that renders correctly), `Accordion Chevron Up`, `Accordion Chevron Down`.

## Legacy custom icon set — flagged for deletion
A section literally named **"Custom Icons (Deprecate When Possible Then Delete)"** exists (found via a raw page metadata dump, not `search_design_system` — this section may not be indexed for search). Contains status icons: `Icon/Status/{Complete, Incomplete, In Progress, Warning, Archive, Draft}`, each with Medium (24px) and Small (16px) size variants. Do not build new UI against these — they're explicitly slated for removal. `Icon/Status/Archive` still surfaced in a live `search_design_system` result too, so it may still be in active use somewhere despite the deprecation intent — worth flagging to a design-system owner if you find it referenced in product code.

## Other deprecated icon-adjacent components
`Icon/DEPRECATED Info Tooltip` (component_set) — superseded by the standalone `Tooltip` component, see [[reference-design-system-components-core]].

## Feature-specific icons
`Icon/New Chat`, `Icon/Centered Small Gripper` — one-off icons tied to specific components (Rowan chat, drag handles) rather than the general Lucide set.

How to apply: default to `Icon/Lucide/*` for any new icon need. Only reach for `Icon/Lucide-style Custom/*` when Lucide genuinely lacks the icon. Never start new work from the "Custom Icons (Deprecate When Possible Then Delete)" section.

## Real gotcha, 2026-09-22: don't trust a narrow `search_design_system` query to prove an icon is missing
Needed a lock icon (Rowan-in-Commercial, Customizer build — a feature-flagged/enterprise-gated state). Queries like "lock icon locked feature" and "Icon Lucide lock closed" only surfaced `Icon/DEPRECATED Lock` — concluded (wrongly, and said so to Jackson) that no real lock icon existed in Constellation. Jackson pushed back ("why can't we just use this?"); a plain one-word query, `"lock"`, immediately surfaced the real, current components: **`Icon/Lucide/lock`** (added 2025-12-10), plus `Icon/Lucide/lock-open` and `Icon/Lucide/lock-keyhole` — all live, none deprecated. **Reusable lesson: a multi-word/descriptive `search_design_system` query can silently under-match and rank a deprecated component above a real one that exists under a plainer name — before concluding an icon/component genuinely doesn't exist, retry with the single bare noun, not just a phrase.** Don't declare a design-system gap to a stakeholder without that retry.

## Real spec found: Confluence "Iconography" page (PD space), authored by Ryan, status ADOPTED
`https://optisense.atlassian.net/wiki/spaces/PD/pages/1170669598/Iconography` — the documented, official spec (not inferred). Key lines: **"Stroke Weight: Use the default Lucide stroke width of 2px at a 24x24 size. The stroke should be scaled proportionally for other sizes (e.g., 1px at 12x12)."** and **"Scaling: Set the 'Vector' layer to scale in both the horizontal and vertical directions. Use the Scale tool (K) in Figma to resize icons in place or in components, to ensure that the stroke weight is scaled appropriately."**

This is the root cause of a real, recurring bug found and fixed in [[project_design_system_audit]] (2026-09-29, Ryan flagged it "a few times"): icons resized via a plain drag/`resize()` instead of the **Scale tool (K)** keep their vector geometry scaled but their `strokeWeight` un-scaled at the native-24px value — producing a smaller glyph with the same absolute (too-thick) line weight. Found 3 bugged icon groups this way in the Staging file (`globe` @20px, `sun`/`moon-star` @16px in Segmented Control Item, spinner `chevron-up`/`down` @14px) alongside several correctly-scaled ones proving the formula (`2 × displaySize/24`) is right. **How to apply going forward:** whenever a Lucide icon instance is used below 24×24, check its vector's `strokeWeight` against `2 × (displaySize/24)` — don't assume a resize was done correctly. When resizing an icon by hand in Figma, always use the Scale tool (K), never a plain corner-drag resize.

**Jackson double-checked with Ryan before extending the fix**: confirmed Ryan's ask is proportional scaling at any size (matching the Confluence doc exactly), NOT a hard restriction to only 24px/12px — arbitrary in-between sizes (16, 18, 20px etc.) are fine as long as the stroke is scaled correctly. Don't resize icons to force them onto just two sizes; only fix the stroke-weight math.

**Archive page swept too (2026-09-29), same file (`DeV14owQKvNZY4rz0tRkCo`, page `230:6649`):** 30 more mismatches found and fixed — a bigger and more varied set than the Tasking page's 3 groups:
- `calendar-1`/`ruler`/`sun`/`cpu`/`focus`/`square-stack` @16px in `Archive/Image Metadata` (used repeatedly across every `Archive/Image Card` instance) — stroke was `0.8867` instead of the correct `1.333`. Not the native-unscaled bug this time — a different wrong value, roughly 2/3 of correct, suggesting a double-scale-down error rather than a missed scale.
- `chevron-right` @16px in `Data Field` — same `~0.889` (also ~2/3 of correct `1.333`) pattern.
- `shopping-cart` @12px in `Buttons/Button` (the cart/checkout button on Archive image cards) — stroke was `0.5` instead of correct `1` — this one was *too thin*, the opposite direction of the usual bug, confirming this isn't always simply "forgot to scale down from native" — sometimes it's just a wrong manual value in either direction.
- `info` @20px in `Thumbnail` (×3) — the classic native-unscaled bug (`2` instead of `1.667`), same pattern as the Tasking page findings.

Re-scanned after fixing: zero mismatches remain on the Archive page. Screenshot-verified on a full `Archive/Image Card` (calendar/ruler/sun icons in the metadata row, cart icon on the price button) — clean, no clipping, proportionally thin strokes throughout. **How to apply going forward: don't assume the bug only looks like "native stroke left unscaled" — also check for icons that were scaled to some other wrong intermediate value (too thin OR too thick) rather than just the native default. The `2 × (displaySize/mainW)` formula check catches all variants, not just the one most-commonly seen.**

## Ryan's formal writeup: "Icon Stroke Scaling Issue in Figma (Constellation)" (2026-09-29)
`https://optisense.atlassian.net/wiki/x/G4C2kw` (Confluence page `2478211099`, Ryan's personal space) — status "Investigation complete, fix pending." This is the root-cause writeup behind the resize-vs-K-tool bug already documented above; supersedes the earlier simplified explanation with the real mechanism and a full audit.

**Root cause:** Figma stores a *scale factor* on a scaled instance; rendered stroke = stored stroke × scale factor, independent of the instance's actual width/height. Four distinct failure modes, not just one:
1. **Resized, not scaled** — dragged with handles or typed W/H instead of the Scale tool (K). Scale factor stays 1, so stroke stays at the native 2px regardless of the smaller display size (the case already documented above).
2. **Stale scale factor** — scaled with K, then resized normally afterward; stroke keeps the *old* scale factor, now wrong for the new size.
3. **Double scaling** — a stroke override already stores a pre-scaled value, then the instance slot's own scale factor gets applied on top of it *again*, producing a too-thin result (e.g. 0.89px instead of 1.33px at 16px). This is the icon-swap-inside-a-scaled-slot case — matches Constellation's own "flatten to a single Vector layer on swap" guidance, which preserves color overrides correctly but also preserves stale stroke overrides, which then get double-multiplied.
4. **Typed-in stroke values** — someone hand-typed a stroke weight that doesn't match the correct formula for that size.

**Correct stroke-by-size table** (2px stroke at 24px is the Lucide/Constellation baseline, scales proportionally): 12px→1px, 16px→1.33px, 18px→1.5px, 20px→1.67px, 24px→2px, 32px→2.67px. Matches the `2 × (displaySize/24)` formula already in use above.

**Library audit results:** 1,700 icon components scanned — the 1,577 core Lucide icons are clean (24×24, single Vector layer, 2px stroke, Scale constraints); the bugs are all in *instances*, not the source components. Buttons/Navigation/Feedback instances scanned 100% correct; wrong instances found in Forms (3), Menus (2), Tasking (5), Icons-page exploration (2) — all involving a stroke override inside a scaled or nested instance (failure mode 3). Overlays, Disclosure, Cart, Map, and other organism pages not yet scanned as of this writeup.

**This is a known, unfixed Figma platform bug** — reported on the Figma forum since 2021, open feature request from May 2026, no official fix. Community workaround: outline the icon strokes (converts stroke to fill, so there's no stroke value left to go stale) — Ryan is considering this as the structural fix but it requires a migration pass for existing stroke-color overrides, ideally scripted on a Figma branch. Team rule in the meantime: **only resize icons with the Scale tool (K); never type a stroke weight by hand; if a stroke looks wrong after a swap, right-click the Vector and reset the stroke override rather than retyping a value.**

**How to apply going forward:** when auditing or building with icons below 24×24 (or any nested/swapped icon inside a scaled slot), check for all 4 failure modes, not just "was K used" — a correct-looking scale-tool use can still be wrong if it's failure mode 2 or 3. The stroke-by-size table above is the authoritative check regardless of which failure mode produced the mismatch.

## 2026-11-16: recurred widely in Staging's My Orders build — page-wide audit pattern confirmed
While rebuilding the horizontal stepper's icon sizing in [[project_my_orders_audit]] (32px→24px circles, per real Steps component DOM measurement), detaching+resizing each icon glyph left its stroke weight stuck at the pre-resize value unless explicitly reset afterward — a live reproduction of failure mode 1 ("resized, not scaled") from Ryan's writeup above. Separately, and unrelated to that fix, found the same native-2px bug already present on 24 other icon instances across the same page: 9× `pencil` @10px (in every "Add name" row), 14× `chevron-up` @20px (every disclosure header), 1× `info` @16px — all stuck at stroke=2 regardless of actual size.

**Audit script that found and fixed all of them in one pass:** `page.findAll(n => n.type === 'INSTANCE' && n.name.startsWith('Icon/Lucide/'))`, then for each instance compare `vector.strokeWeight` against `2 * (instance.width / 24)` with ~0.02 tolerance, and set the vector's `strokeWeight` directly to the computed value when mismatched (no detach needed for a stroke-weight-only fix — only geometry resize needs detaching, per [[feedback_figma_nested_instance_resize]]). Re-ran the same audit after fixing to confirm zero mismatches across all 64 icons found on the page.

**How to apply**: whenever icons are resized, detached, or swapped anywhere in a Staging/Constellation file, run this exact page-wide audit afterward rather than only checking the icon you just touched — the bug recurs independently across unrelated icons on the same page, and the detect-and-fix script generalizes cleanly to all of them in a single call.

## Code-side history (per Ryan, 2026-08-21 Design System Review)
Engineering previously used a mix of icon sets, mainly **React Icons**, before the Lucide standardization. That migration is now mostly done on the code side too, which lines up with Lucide being the Figma standard — so Figma and code should be reasonably aligned on icons specifically, unlike some other areas (see [[reference-design-system-migration-status]] for broader Figma/code drift).

## Real-code chevron size audit, 2026-11-25 (`optisense/skyfi-web`, `packages/ui`)
Pulled during the [[project_mosaic_ordering_prd]] chevron/click-select debate with Ryan, to check what chevron size the platform actually uses before building anything new. Tallied ~30 of 41 `Chevron*` usages found via GitHub code search:

- **16px is the dominant real-code convention** (~9 instances, via `size={16}` or Chakra `boxSize="4"`) — used across dropdown/selector triggers (org selector, sub-org selector, admin combobox), menu items (basemap context menu), sidebar nav, and the archive card's own "View Here" link.
- Other sizes seen, much less frequently: 18px (×3, admins combobox / inherit-to-suborg toggle / capture-opportunity button), 20px (×2), 14px (×2), 12px (×1), 24px/`boxSize="6"` (×1), plus a few Chakra token sizes (`size="sm"`, theme-dependent not fixed px) and several with no explicit size (inherits default).
- **The one outlier relevant to archive/mosaic work**: the shared `ExpandableImageListItemFullView.tsx` card-expand chevron (`ChevronUp`/`ChevronDown`) is **20px** — larger than the platform's 16px norm. It's the one chevron most likely to come up when working on archive/mosaic card interactions, so don't assume it reflects the platform standard.
- **Real finding, not just a size note**: that same card-expand chevron is **not an independent clickable hit-target** today — the `onClick` lives on the entire row `Flex` (image + metadata + chevron together), so clicking the chevron does exactly what clicking anywhere else on the card does. The **compact/list view** (`ExpandableArchiveListItemCompactView.tsx`) has **no expand/collapse chevron at all** — expand state is shown only via background color change, with the whole row click-to-toggle.

**How to apply**: if a future build introduces a genuinely new "click the chevron specifically to expand, click elsewhere to do something else" split-target pattern (e.g. the mosaic-mode chevron=expand/card=select proposal), that's a new interaction, not a preserved one — today's chevron is a decorative state indicator riding on one whole-card click handler. If a new dedicated chevron size is needed, 16px matches the platform norm; the existing 20px card chevron is specific to that one component, not a system-wide standard.

## Design Sync, 2026-11-30 — icon-vs-label color rule ratified; chevron/arrow sizing flagged as still genuinely undefined
Ryan raised this in the design sync (surfaced via a note he'd written the prior Tuesday, ~11/25, possibly from Daniel's menu work): across buttons/menus, an icon paired with a label has been styled inconsistently — sometimes the icon is one step lighter/lower-contrast than the label text, sometimes the same color — and the team has never actually defined which is correct.

**Ratified rule**: when an icon represents the **same concept/action as its adjacent label** (e.g. an icon directly inside a button, tied to that button's own action — Jackson's example: "Select Capture Opportunity" with its icon), **the icon and label should be the same color** — not one step muted. Reasoning from both sides: Jackson's default has been "only make them different if there's a specific reason for the difference, or a reason to visually connect them" — and since a paired icon+label are already conceptually connected, same-color is the default. Ryan's counter-consideration (not adopted, just discussed): a lighter icon can draw more attention to the text itself, especially since generic Lucide icons aren't always instantly recognizable — but he didn't feel strongly enough to override the same-color default.

**Chevrons/indicator elements are the explicit exception**: these are not "paired with a label representing the same concept" — they're own affordance signifiers, and should stay **muted/one step down** by default, with a **hover state that darkens them** (so there's room for a visible state change without starting from max contrast). This matches the existing convention, now just codified rather than assumed.

**Deferred, not forgotten**: both floated adding a subtle brand-color accent to icons post-2026-rebrand (see [[project_skyfi_rebrand_2026]]) once there's a bigger palette to work with — explicitly not now, and both acknowledged this probably won't get implemented by engineering before the rebrand lands anyway regardless.

**Chevron/arrow icon SIZE was undefined at sync time** — Ryan found instances at both 16px and 20px with no documented standard (consistent with the real-code audit above, which also found no single dominant size for card-expand-style chevrons specifically, vs. 16px being the norm for dropdown/menu chevrons). Ryan's ask: define real sizes **per context** and add it to the wiki.

**Resolved, 2026-11-30 (same day)**: audited the real Constellation master components directly (fileKey `Wp2S9zsRL4Xkc6l0G4oqjd`) rather than guessing, and found a clean, already-real ladder just never written down:
- **Inside a `Buttons/Button`** — matches the button's own `Size` variant: lg 18px · md 16px · sm 14px · xs 12px (confirmed on the real master, e.g. `Icon/Lucide/target` at each size).
- **Accordion/disclosure expand-collapse toggle, standalone** — 24px (`Buttons/Accordion Button`'s `AccordionIcon`, `Disclosure/Section Header`'s Actions-slot icon, and the circled `Icon/Lucide-style Custom/Accordion Chevron Up/Down` icons all agree).
- **Trailing "drill-in" chevron on a list/settings row** — 18px (`App/Settings/Item`).
- **Dropdown-select trigger, menu, or sidebar nav** — 16px, matching the real-code dominant convention from the 11/25 audit above (no dedicated Figma component for this one yet).
- **Known exception, not a 5th bucket**: the Archive card-expand chevron (`ExpandableImageListItemFullView.tsx`) stays at 20px, legacy — flagged to migrate to the 18px or 16px bucket next time that component is touched, not copied as a pattern.

Written up and published to the real "Iconography" Confluence page (PD space, id `1170669598`, now version 11) under a new "Chevron and Arrow Sizing by Context" section, plus a matching bullet added to that page's Do's and Don'ts — this was Ryan's literal ask ("pick a number and put it in whatever that spacing and sizing wiki page is"); landed on the Iconography page instead of the Spacing and Shape page since the content is specifically about icon sizing, not spacing tokens.

**How to apply**: treat "icon = same color as label when representing the same concept, muted-with-hover-darken for chevrons/indicators" (color) and the 4-bucket size ladder above (18/16/14/12 inside buttons, 24 for accordion toggles, 18 for row drill-ins, 16 for dropdown/menu/nav) as ratified, documented rules — both now live on the real Iconography wiki page, not just in memory. Point anyone asking "what size should this chevron be" at that page rather than re-deriving it.
