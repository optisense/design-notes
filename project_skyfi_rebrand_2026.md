---
name: project-skyfi-rebrand-2026
description: "SkyFi 2027 rebrand: announced ~2026-11-06; as of 12/29 palette is real (TEMP Primitives + 'TEMP Rebrand WIP' mode in Constellation Semantic Tokens) and Ryan has a 22-screen 'Rebrand Sandbox' in Screen Archive. Cream/black/electron-yellow/sky. Read this first for any rebrand work."
metadata:
  node_type: memory
  type: project
  originSessionId: design-sync-20261109
  modified: 2026-12-29T15:17:14.368Z
---

Surfaced out of nowhere at a Thursday (2026-11-05/06) leadership review — Ryan: "oh by the way, we're completely rebranding, guys." Scope unknown as of the 2026-11-09 design sync. A scope-reveal meeting originally set for Friday (2026-11-06) was pushed to **2026-11-10** — check with Ryan whether that happened and what came out of it, since this memory predates that meeting.

**Why this matters, in Jackson's own words from the sync:** the two biggest open risks are (1) how much it touches the design system's colors and typography — "logos are actually the easiest ones sometimes, but the typography and the colors... that can really be a pain" — and (2) how hard it hits **Rowan specifically**, since real design investment already exists in Rowan's current gold-gradient branding language (see [[reference_design_system_rowan_feature]], [[project_rowan_gold_components]], [[project_rowan_color_token_audit]]). Ryan's exact concern: "we could keep investing in the stuff we were working on with the Rowan branding and we had the style refreshes, but now... are we going to just completely change it again?" One early signal from what Ryan glimpsed: it wasn't just a single accent-color swap, it looked like a fuller palette — "if they're presenting an entire palette we have to figure out how it works in product, that's a whole nother beast."

**Possible silver lining Ryan floated, tied to the rebrand opportunity (not decided, just raised):**
- Rowan's own Welcome screen background (today a static "desert" scene, which both have called boring) could become more dynamic — changing by time of day, by visit, or by user segment/signup type.
- A long-standing idea from Ryan and Dominic: add more visual depth/elevation/"less flat" feel platform-wide (ties to the shadow/elevation work already underway, see [[reference_design_system_spacing_shadow]]) — buttons, chips, and inline alerts currently read as equally flat, making it hard to tell interactive elements from informational ones at a glance. Ryan has already drafted an initial "Elevation" page addition (shadow + corner-radius proposals) in the Constellation Wiki and asked Jackson to review/comment — not yet looked at as of this sync.

**How to apply:** treat this as a live wildcard that could invalidate or redirect in-flight Rowan branding/styling work — don't treat current gold-gradient/dark-mode Rowan direction as a safe long-term bet until the rebrand scope is known. Check in with Ryan for what came out of the 11/10 reveal meeting before investing more design time in anything color/typography-adjacent for Rowan specifically.

## Status check, 2026-11-23 Design Sync — still no real update, next deliverable named

Ryan: nothing new has come from the agency/brand side since the last check-in, and nothing further is on the calendar yet — he's been deliberately holding off rather than chasing it, and plans to proactively reach out to **Evan** (agency/brand-side contact, new name in this file) next week if he hasn't heard anything by then. **Next expected deliverable, per Ryan**: a finalized color palette, broken down into shades/tints, so design can actually start testing how it looks in-product — this is still the next step, unchanged from whatever was expected before.

**How to apply**: still nothing actionable to build against. If Jackson hears from Ryan after he follows up with Evan next week, that's the trigger to revisit this file with real scope/palette info.

## 2026-12-29 update: the palette and Ryan's mockups now exist (read-only review, nothing edited)

Jackson told me "we are doing a rebrand in 2027" and there will be lots of rebrand work. Supersedes the "nothing actionable" status above.

**Where it lives**
- Constellation Library `Wp2S9zsRL4Xkc6l0G4oqjd`, variables view node `626:1304`. Collections: `Primitives Tokens` (369), `Semantic Tokens` (220; modes Light / Dark / **TEMP Rebrand WIP**), `TEMP Primitives` (127, id `VariableCollectionId:4621:817`), `Table Row Highlight`.
- Ryan's mockups: SkyFi Screen Archive `JEIDeLGcOeibHPtYAP1vaQ`, canvas node `530:4586` "🚧 Rebrand Sandbox", section `865:18555` "Rebrand Sandbox · Lighter · Warm". 22 frames at 1440x1024: Home (glass panel over map), Tasking x4, Archive, My Areas (+ card redesign), Cart, My Orders + Details, Analytics x3, Drive x2, Projects PL-02/03A/03B/04. Off to the side: "New Components" section `620:19191` (Rebrand versions of Side Nav item, Feature Tile, Provider Option, AOI Toolbar/Action/Widget, Cart Sidebar, Cart Item Recurrence, AOI Card, Analytics Product Card), button tier sheet `892:28243`, table row states `1083:15405`.

**Brand primitives:** cream `#fffaf3` (replaces white), desert `#d7c6ab`, camel `#a59170`, swamp 300 `#505445` / 600 `#1b1f11`, black, electron `#effa1e`, sky `#59dbff`. "temp" ramps for cream/desert/camel/sky/electron/swamp/red/orange/yellow/green (+ `temp blue`, identical to sky). Sand 900 `#2C251C` in Ryan's notes = `temp cream 900`.

**Semantic mapping (Light to Rebrand WIP, 65 of 220 tokens change):** grays go warm cream (bg=cream, bg subtle=cream 100, bg muted=cream 200, border=cream 200); primary button black, hover swamp 800 (`temp swamp 800`), active swamp 600; secondary button cream; attention button orange 400 to electron; selected bg / highlight / Rowan chat bg orange/yellow 50 to electron 50; focus ring + brand secondary to sky (ring sky 500, fg sky 700, solid sky); shadows `#18181b` to pure black, same alphas; legacy tokens remapped warm too.

**Ryan's design language:** near-black side nav, cream surfaces layered by depth (bg / bg subtle / bg muted), one solid black primary per region, tonal/ghost buttons as sand 900 at 8/12/16% and 6/10%, segmented track 6%, old outline button marked "retire". Table rows: hover warm tint no lines; selected deeper tint with black line above+below; hover-on-selected one step deeper. Electron yellow for badges/RECOMMENDED chips, sky for AOI/map accents.

**Open issues / gotchas I found**
- Ryan's sandbox tokens `theme/brand/button tonal (custom)`, `button ghost hover/active (custom)`, `background/segmented track (custom)` are NOT in the library's Semantic Tokens (absent from the Light-vs-Rebrand diff), likely sandbox-only; need graduating.
- Name collision: existing `swamp 300` = `#505445` vs `temp swamp 300` = `#a9ad9b` (same for 600). Needs a plan when temp ramps graduate.
- `temp blue` duplicates `temp sky`; cream/desert/camel ramps are near-identical warm neutrals (possible consolidation). Some temp tokens are aliases (cream 200/400, sky 400, swamp 700/900).
- Tasking sandbox frame `865:18995` showed blank provider card labels and an empty "Optical |" row in screenshot; check live before trusting.
- Not yet checked: typography/logo changes in the rebrand, Rowan gold-to-new-palette plan, whether sandbox frames use hardcoded hex vs bound variables.

**How to apply:** for rebrand work, use the `TEMP Rebrand WIP` mode and `temp *` primitives as the source of truth (never hardcode hex, see [[feedback_real_tokens_and_type_styles]]); ask Jackson/Ryan before editing Constellation ([[feedback_ask_before_constellation_changes]]). Related: [[reference_design_system_colors]], [[project_rowan_color_token_audit]], [[project_surface_container_component]].

## 2026-12-29: Rowan accent test in sandbox (dark mode kept)
Jackson's ask: keep Rowan in DARK mode, swap only orange/gold to yellow (electron) in one frame and blue (sky) in another. Built in Screen Archive page "↳ Rowan Explorations" (`1134:116957`): source paste "Plus Menu" `1134:117198`, "Plus Menu · Dark · Yellow" `1137:12485`, "· Blue" `1137:12533`. Source was Rowan in Commercial `iMCMHXCIhInH1D1DEb0bYu` node `2689:36436`.
- Plugin API can't copy nodes across files: have Jackson copy/paste the frame into the target file, then clone + edit. Library instances stay linked.
- Orange lives in: Rowan logo `Base` gradient + drop-shadow glow, `Rowan/Suggestion` gradient fill+stroke, `Rowan/Project Card` (Theme=Rowan) gradient stroke, side-nav `Pro` badge (`theme/orange/Pro Orange`). Gradient stops/effects bound to library vars (electron, temp electron 300/500/600; sky, temp sky 300/600/700). Variable keys come from `search_design_system` (entity variable, e.g. "electron").
- The library Semantic Tokens collection has no dark rebrand mode; Light-mode "TEMP Rebrand WIP" on a dark Rowan frame leaves dark page bg (hardcoded `#121216`) with dark text. Open question: real dark rebrand semantics.
- Editing paints inside nested instances can invalidate node ids mid-traversal: collect ids first, mutate by id. Screenshots can lag a fresh edit; re-take.

## 2026-12-29 (later): Rowan accent exploration, final state (Jackson: "great")
Page "↳ Rowan Explorations" `1134:116957` in Screen Archive. 5 source screens (originals, column x=-1540): Plus Menu `1134:117198`, Resources widget · Collapsed `1134:118592`, Rowan · Existing Chat `1134:118903`, Welcome • Skills Keyboard `1134:119243`, Sidecar `1134:119318`. Dark mode kept; ONLY orange/gold swapped, everything bound to library `TEMP Primitives` vars. Columns: Yellow (x=0) / Blue (x=1540) / Army Green (x=3080). Sidecar variants + Welcome-green sit on lower rows (y=5278 / 6400) so they don't overlap. Green IDs: `1154:15314` `1154:15361` `1154:15418` `1154:15540` `1154:15615`. Swamp tried first and rejected ("just looks grey"); deleted.
- Mapping (yellow): accent=`electron`; gradient fills electron→temp electron 300 (buttons widened to electron→400); gradient strokes turned down to temp electron 400→600 (Jackson: full-bright was too hot); dark highlight (RowanMenuItem, was colors/gold/800)=temp electron 700 (Jackson tuned); pale outline=100; glow=300. Blue: temp sky 300/`sky`, strokes 300→600, buttons 300→500, highlight sky 700. Green: temp green 400 accent, fills 300→500, strokes 400→600, highlight 800. Jackson hasn't picked a winner yet.
- Green = `temp green` status ramp, not an agency token; no olive/army token exists. Offered warmer olive via temp electron 500/600 if it reads too fresh.
- Process lessons: clone first, recolor in a SECOND call (fresh clones hide nested instance content from findAll). Never mutate by "any 2-stop linear gradient" (it recolored the black logo glyph and the page/sidecar backgrounds; restored from originals). Use an orange-hue scan, collect ids then mutate by id, bind via setBoundVariableForPaint / gradient stop boundVariables / setBoundVariableForEffect. Moving frames between pages changes node ids; re-list the page. Screenshots can lag a fresh edit, retake. Cross-file copy is impossible from the plugin API: ask Jackson to paste.
