---
name: project-rowan-home-integration
description: "Exploration of integrating Rowan (SkyFi's AI agent) more deeply into the home screen and feature-specific flows, moving away from a single generic chatbot surface"
metadata: 
  node_type: memory
  type: project
  originSessionId: 4cec16cf-8db8-4684-aec0-39e0002e3806
  modified: 2026-09-08T20:40:21.782Z
---

Started 2026-08-27. Jackson wants to iterate on the SkyFi home screen and integrate Rowan more deeply, making the AI's tools/journey specific to each feature rather than one generic chatbot panel.

## Reference Figma files
- **Home Screen**: `gzmqVpCQuXDgrtt17dYO6x` ("🟢 SkyFi Home Screen - Rowan"), frame `2001:3047` ("Homepage"). Current layout: full-bleed satellite map background, left icon nav rail (Task/Existing Images/Analytics/3D, My Orders/Areas/Cart/Profile, Support/Help), and a centered "Hello SkyFi!" card with 3 primary tiles — Order new image (Task a Satellite), Explore Existing Images (Commercial/Open Data), Analytics (Browse Analytics) — plus a promo banner and quick links (View my orders, View sample images, My profile, Organization profile). No Rowan entry point visible on this frame beyond a nav-rail icon.
- **Rowan in Commercial**: `iMCMHXCIhInH1D1DEb0bYu`, two pages:
  - `0:1` — **"👉 🟢 Initial Release (Aug 18) · 🔵 ESRI Milestone"** — the currently-shipped version. Sections: Existing Rowan UX/Design Audit, Commercial Rowan initial RESIN re-use mocks, Text Formatting, Thinking State Refinements, User Feedback, Cards and Carousels, Actions and Sources, Logged Out UX.
  - `734:4147` — **"🟡 Post-Release & v2"** — forward-looking exploration, already tackling the "make it more specific/grounded" problem via: Skills/Slash Commands, @ Tagging, Context Chip Explorations, Location Grounding, Rowan Settings, Branding on Automated Actions, Suggested Prompt UX Fix, Expanding Button Treatment, Promos in Rowan, Memory Explorations, Usage Limits.

## Current Rowan UI (as designed/shipped)
Full-screen dark takeover reached from the nav rail (same persistent left nav as the rest of the app), with a "Show in Sidecar" option. Structure: "Good Morning, [name]." greeting → single large input ("Search a place, ask for imagery, or describe what you want to watch...") with **context chips** pinned inside it (date range, site/order ID) → "Try adding" suggested-prompt pills → "Pick up where you left off" cards (in-progress order, new imagery on a watched AOI, recent project).

**@ Tagging**: typing `@` opens a mention picker over recent images/AOIs/orders to ground a query to a specific entity — team is actively building an entity ontology (unifying AOIs, orders, images) to support this, per design notes on that page.

**Why this matters:** the team has already invested real design effort in making the single generic chat surface context-aware (chips + tagging + ontology), rather than building separate per-feature surfaces. Any new direction should reckon with that existing investment rather than ignore it.

## Direction chosen (2026-08-27)
Jackson's call: **keep the existing full-screen Rowan chat window as-is**, and separately build **inline AI actions embedded directly in the app's own UI** (no chat window) across many areas/flows — this is brainstorm option "H" from the discussion (point-of-decision assists), not a chat redesign. First build target: the **home screen**, iterating there before touching Tasking/Archive/Analytics (those flows' source files still aren't identified — see open question below).

## Home screen build — iteration history (2026-08-27/28)
All exploration lives in the Home Screen file (`gzmqVpCQuXDgrtt17dYO6x`), page "↳WIP / Sandbox" (`432:727`), as sibling frames next to the original `Homepage`. Iterated through several structural/visual passes; **latest frames are the ones that matter**, earlier ones kept only for comparison:

**Structural evolution:** (1) Rowan content as a footer strip inside each tile → (2) pulled out into 3 separate black/gold cards below the tile row → (3) pulled back **inside** each tile, living directly under that tile's own CTA button (e.g. under "TASK A SATELLITE") — this final structure is what "inline action" ended up meaning in practice: not a separate Rowan zone, but content welded into the existing card the user is already looking at.

**Content variants** (three parallel ideas, each still worth comparing):
1. **Insights only** — passive one-line insight per tile ("Best capture window: Tue–Thu shows the clearest skies…"), no call to action.
2. **Insights + CTA link** — same insight, plus a gold "→" link ("Task for Tue–Thu →") that would deep-link into the flow with context pre-filled. This is the one Jackson's been treating as the reference/target layout for spacing correctness.
3. **New-user "Try asking"** — for zero-history accounts where insight cards have nothing to say. Uses the real `Rowan/Suggestion` pill component with copy pulled directly from Rowan's actual shipped "Try adding" prompts (find imagery / task a satellite / track changes / what can analytics detect / free open-data imagery), split across the 3 tiles by theme. Headline treatment normalized to match variant 2 (bold "Try tasking" / "Try exploring" / "Try analytics", not the small gray "TRY ASKING" caps label the real product uses) so it doesn't visually break rhythm with the other variants.

**Theme:** built dark/gold first (matching Rowan's own chat surface — black card, gold stroke, gold icons, `Rowan Logo Avatar` component), then a **light variant** matching the home screen's own white-card aesthetic (white fill, same gold stroke/icon accents, near-black titles, medium-gray body — colors pulled directly from the real tile's existing fill/stroke/text tokens, not invented). Light is the version that then got merged into the tiles (step 3 above). Dark separate-card versions still exist as earlier frames but are superseded.

**Rowan badge (avatar + "Rowan" wordmark):** went back and forth — tried one badge on the leftmost card only, tried one on all three — landed on **removing it entirely** from the merged-into-tile versions. Final call was "get rid of all Rowan badges."

**Icons:** contextual icon per tile (satellite / images / atom, swapped per theme) sourced from Constellation Library where possible; for the "capture window" card specifically, pulled a `Generate Photo` icon from the **Staging Constellation Explorations** file (`DeV14owQKvNZY4rz0tRkCo`, "AI View" resource, Outline Rounded/Sharp sets) via `download_assets` → SVG import, since Constellation didn't have a fitting glyph.

**Known gotchas hit repeatedly while building this (useful if resuming):**
- These tiles use nested auto-layout with several `primaryAxisSizingMode: FIXED` wrappers that **don't auto-hug** even after switching to `AUTO` — after appending new content, always explicitly `resize()` each level from innermost to outermost based on actual child bounds (`Math.max(child.y + child.height)`), don't trust auto-hug alone.
- One specific inherited bug ate multiple turns: the tile's button wrapper ("Margin") had a stale oversized fixed height (from a much earlier abandoned attempt) with the button bottom-aligned inside it — looked like a padding bug but was actually `margin.resize(width, paddingTop + buttonHeight)` needed. Had to be fixed **per-frame** (fixing it in one cloned frame doesn't fix the others).
- Moving/removing the legacy stray "Rowan" badge element required care — deleting it with `.remove()` and rebuilding fresh was more reliable than trying to reparent the original (which had inconsistent internal structure — avatar and text weren't always siblings under the same wrapper across different clone lineages).
- Auto-layout frames default to a **white fill** — new wrapper/row frames need `fills = []` explicitly or they silently paint over dark surfaces underneath.

## Current frames (latest state, all in `gzmqVpCQuXDgrtt17dYO6x`)
- **Merged into Tiles - Insights (LIGHT)** — node `2076:213`
- **Merged into Tiles - CTAs (LIGHT)** — node `2076:430` — treated as the reference layout for spacing/rhythm
- **Merged into Tiles - Try Asking (LIGHT)** — node `2076:663`

Earlier superseded frames (dark theme, separate-card versions, pre-badge-removal) still exist as sibling frames on the same sandbox page if historical comparison is ever useful, but the three above are what to open by default.

## Open questions
- ~~Tasking/Archive/Analytics screens' source Figma file(s) still unidentified~~ — **resolved 2026-09-08**: Tasking's real source is "Tasking Revamp" (fileKey `bBUEu096HKrihoFFhLKBl3`); Cart's real source is in the ❖ Constellation Library (`2095:1428`). Archive/Analytics still unidentified. See [[project-rowan-poi-actions-build]] for the point-of-decision work now built against these real files.
- Insights-only vs. CTA-link vs. new-user-pills: no final decision on which ships, or whether all three coexist (returning user with history → insights/CTA; brand-new account → pills). Worth deciding once this moves toward real content/logic.
- CTA links and pills are still static mockups — no real destination/pre-fill behavior specified yet.

## Real-world validation of the "inline action, not chat-only" premise (2026-09-08)
Jackson's own dogfooding of Rowan: asking it something like "find the Hoover Dam" gets a good suggestion back, but there's no way to send that directly into the actual flow — no "open this AOI/order in the app for me," just a suggestion the user then has to manually recreate through the long-form tasking/archive flow. This is a concrete, first-hand case of exactly the gap the inline-actions direction is meant to close, and is worth using when justifying the direction to engineering. Raised during a call with Paul about [[project-customer-pain-points-analysis]]; Paul is planning to pull Rowan-interaction + button-press + ordering data together to see, quantitatively, where users go (or don't go — e.g. cart/checkout) after a Rowan suggestion.
