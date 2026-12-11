---
name: project-rowan-in-commercial-component-swap
description: "Rowan-in-Commercial file (iMCMHXCIhInH1D1DEb0bYu): Ryan's 2-part ask (delete old reference frame, swap v2-design components to real Constellation masters); 10/21 first pass done"
metadata:
  node_type: memory
  type: project
  originSessionId: c60054bf-dc42-49a5-b260-d854e7305746
  modified: 2026-10-21T20:32:16.382Z
---

Ryan commented on the Rowan-in-Commercial file (`iMCMHXCIhInH1D1DEb0bYu`), two asks: (1) delete an old reference frame, (2) "Looking to start swapping the Constellation components in this file (at least the v2 designs)." Jackson approved both ("Yes! Let's do it").

## Part 1: deleted the old reference frame
Removed frame `1674:9537` ("Real Variant Sets — Rebuilt per Ryan feedback") from the `Style Considerations` section (`1503:31628`, page "🟢 v1 Follow-up and Feedback (PD-871)") — 4 sub-frames of gray-vs-gold component comparisons, superseded by the real finished work in [[project_rowan_gold_components]].

## Part 2: scoped and swapped the "v2 designs"
The "v2 designs" are two welcome screens in that same `Style Considerations` section: `Rowan Welcome - Gold Cards` (`1672:10346`) and `Rowan Welcome - Grey Cards` (`1653:18707`).

**Scoping method, worth repeating**: walked each frame's instance tree, checked `.remote` and main-component name on every instance to separate real Constellation components from Staging forks/deprecated ones, then **checked `.visible` on every ancestor** before deciding what's actually in scope — two whole swimlanes in each screen (`Deprecated/Rowan/Project Card` instances, 6 per screen) turned out to be `visible: false`, not live design, so they weren't touched. This is the same "verify real scope before acting" discipline as [[feedback_figma_dont_delete_without_full_scope_check]], applied to a swap instead of a deletion.

**What was actually swapped (live/visible content only)**:
- 10× `Rowan/Suggestion — WIP States (fork, needs promotion to Library)` (5 per screen, "Try Asking" row) → real published `Rowan/Suggestion` (component set key `28a0449392ba08702077d7c5e728427b35ac191f`), `State=Default` — all were already at default (all boolean overlay props false), so this was a clean 1:1 `swapComponent()`.
- 3× `Project Card — Non-Rowan (Gray) States` (Gold Cards screen only, "Pick up where you left off" row) → real published `Rowan/Project Card` (component set key `5ccb0d178319e6c6b7e95582d00064a719e89b8f`), `Theme=Default, State=Default`.

**Real regression hit and fixed**: `swapComponent()` on the 3 Project Cards reset their text overrides to the new master's placeholder content ("SKYFI-2641FI8S / Order complete / Ordered on Oct 7, 2026" on all three) — lost the original distinct per-card copy. Re-set `Top Label`/`Title Text`/`Footer Text` on each to the original content (captured from a pre-swap screenshot since it wasn't saved beforehand) and set the `Card Type#4086:0` instance-swap icon property to a fitting Lucide icon per card. **New gotcha confirmed**: `setProperties()` on an `INSTANCE_SWAP` property needs the target component's **node `.id`**, not its `.key` — passing `.key` throws `"Property value is incompatible with component property type"` and rolls back the whole script (same rollback behavior as every other thrown-error case this project has hit).

**Verified**: fresh screenshots of both screens are pixel-identical to the pre-swap originals.

## Still open / flagged to Jackson, not acted on
- The 12 hidden `Deprecated/Rowan/Project Card` instances (2 swimlanes × 3, per screen) — untitled, `visible: false`. Unclear if leftover cruft to delete or parked for later use.
- Grey Cards screen's own "Pick up where you left off" row was visible but had zero real card instances — fixed, see below.

## Follow-up same day: Grey Cards' empty row, icon color bug, and a flaky Hover-opacity bug
Jackson manually dropped one real `Rowan/Project Card` instance (`2575:8229`) into the previously-empty Grey Cards "Pick up where you left off" row himself (`Project Cards` frame `1653:18737`, `HORIZONTAL` auto-layout, `itemSpacing: 16`, fixed 800px width) and asked me to duplicate it twice more and resize to fit. Cloned it twice (`2576:2328`, `2576:2338`), set all three to `layoutSizingHorizontal: 'FILL'` (→ 256px each with the existing gaps), and gave each the same 3 example contents already used on the Gold Cards screen (Tasking·Port of Houston / Watched AOI·Rotterdam / Gulf Coast monitoring) for consistency between the two comparison screens.

**Icon color bug found, same root cause as [[project_rowan_gold_components]]'s earlier "icon fills hardcoded" finding, recurring on the real published master**: the `Card Type#4086:0` instance-swap property lets you pick any Lucide icon, but the icon master components themselves carry no color binding — the master's own *default* icon only looks right because it has a per-instance stroke override bound to `text/fg muted` (`VariableID:b2e97243a1a4931b14ce36948dc014d4947c3004/2020:6`). Swapping to a *different* icon via `setProperties()` brings in a fresh instance with the icon's raw unstyled stroke (solid black) — the override doesn't carry over. **Fix**: after any `Card Type` instance-swap, explicitly rebind the new icon's Vector stroke color to `text/fg muted` via `figma.variables.setBoundVariableForPaint(paint, 'color', v)` (direct array/object assignment throws `"fills and strokes variable bindings must be set on paints directly"` — must go through `setBoundVariableForPaint` then reassign the whole `strokes` array). Applied to all 5 non-empty-icon cards across both screens.

**Theme=Rowan content pull**: Jackson wanted the first Gold Cards card (`1672:10378`) set to the real `Theme=Rowan, State=Default` variant (confirmed intentional, not a mistake — he'd changed it live via the Figma UI) with its actual master content, not a guess. Read the real master node directly (`4052:823` in Constellation) rather than assuming — "Previous Conversation" / "Recent images Sofia" / "Sep 10, 2026", icon intentionally `hidden: true` for this variant (not a bug) — and applied that exact text to the instance.

**Real, reproducible-but-flaky bug found while testing Hover**: switching that same card to `State=Hover` via the Figma UI left its Hover-tint overlay fill (a `SOLID` paint, unbound opacity) at `opacity: 1` instead of the real master's `0.12` — washing the whole card out in flat gray instead of a subtle tint. Confirmed by diffing against the real master's `Theme=Rowan, State=Hover` fills directly (3-layer fill array: gold gradient → near-black base → light overlay at `opacity: 0.12`). Fixed by reassigning the fills array with the correct literal opacity, verified it held on a fresh re-read (this exact class of bug has a history of silently reverting — see [[project_rowan_gold_components]]'s "flaky opacity writes" sections). **This is the same underlying platform flakiness already documented, but new in that it happened through plain native UI variant-switching, not just scripted paint writes** — meaning any consumer could hit this just by clicking through states in the properties panel, not only via the plugin bridge.

**Swept the rest**: cycled all 6 card instances (both screens) through Hover/Active/Disabled and checked fill opacity (`Theme=Default, State=Hover` expects `fills[1].opacity = 0.08`; `Theme=Rowan, State=Hover` expects `fills[2].opacity = 0.12`; Disabled uses node-level `.opacity = 0.4`, not paint opacity, and wasn't affected) against the real master's baseline for each variant, fixing any mismatch. All 5 others came back clean on this pass — only the one card Jackson had already flagged was actually wrong, so this looks like genuine nondeterministic flakiness in the bridge/platform rather than a systemic construction bug in the master. Restored every card to whatever State it was in before the sweep (5 back to Default, the one Jackson was testing left at Hover).

Related: [[project_rowan_gold_components]], [[feedback_figma_dont_delete_without_full_scope_check]], [[feedback_constellation_publish_workflow]], [[feedback_figma_screenshot_and_variable_resolution]]
