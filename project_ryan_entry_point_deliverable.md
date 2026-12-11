---
name: project-ryan-entry-point-deliverable
description: "Built the side-by-side entry-point comparison board + open-questions panel Ryan asked for in his 10/21 Slack message, on the Collection Orchestration Phase 2 Multiple AOI page. 2026-10-27 AM: Yordan picked 3 priority entry points off this board (file upload, start from Project, start from My AOIs); Tab-1 idea ruled out. 2026-10-27 10:15am: Ryan reviewed the same 3 after Jackson synced with Yordan — reframed as Upload from Tasking / Upload from My Areas / Start from Projects; Projects direction PM-confirmed (see [[project_phase2_open_questions_audit]])."
metadata: 
  node_type: memory
  type: project
  originSessionId: 4af29214-9245-414f-9677-ec607cad2f51
  modified: 2026-10-27T16:37:10.909Z
---

Ryan's Slack message (sent 2026-10-21) asked for two things ahead of a call: (1) a handful of potential flows/entry points shown side-by-side, one showing full handoff of multi-AOI to Projects; (2) a clear, visual list of the big open concerns to step through live — naming upload-vs-drawing, tasking-vs-archive-with-multi-AOI, and multi-vs-single-select/bulk-assign. Nothing matching this had been built yet as of 2026-10-22 morning (checked — the "chat this afternoon" Ryan mentioned isn't logged either).

**Built 2026-10-22**, on fileKey `VoE2GKSPRffYrw8ZUsF24i` ("Collection Orchestration"), page **"🚧 Phase 2: Multiple AOI"** (`1279:28677`) — same page as the rest of this project's work, placed at a clear canvas area (`x=20000, y=-2000`) well away from existing content.

**Comparison board** (`💬 For Ryan — Entry-Point Options (10/22)`, node `1820:10668`) — 4 columns, each a real cloned-and-flattened pair of actual screens (not mockups), reused from already-built work rather than invented:
- **Option 1 — Upgrade from single-AOI** (Round 13): baseline (`1417:5438`, now renamed "Phase 2 — Entry (0: single AOI, add-AOI link)") → drawing-2nd-AOI moment (`1419:5672`, "Phase 2 — Entry (1: drawing 2nd AOI)"). Note: the original Round-13 node IDs (`223:1350` etc.) were stale/deleted — re-found by name search on this page.
- **Option 2 — Full handoff to Projects ★** (Round 68, explicitly "the screen that will actually ship"): no-project picker (`1693:9175`) → in-project one-click (`1693:9645`), on the real "LoC+Rec (2: Footer)" screen (`1558:3064`). This is the one Ryan specifically asked to see.
- **Option 3 — Header dropdown entry** (Round 65): Concept A closed (`1654:8191`) → Concept B open (`1654:8454`, found via parent-sibling traversal since its ID wasn't recorded in memory).
- **Option 4 — Auto-create on multi-AOI detect** (Round 69, Ryan's newest idea): auto-create moment with Undo (`1758:9730`) → opt-out toggle at Cart (`1762:10035`).

Each screen was rendered via `get_screenshot`, uploaded into the file with `mcp__figma__upload_assets` (8 parallel uploads), then resized to a consistent 400×285 thumbnail and arranged into labeled columns with a one-line tradeoff under each — flattened images, not live component trees, since this is a discussion artifact, not a prototype.

**Open-questions panel** (`💬 Open Questions Panel (10/22)`, node `1820:10689`), directly below the board — 3 color-coded callout cards (amber = needs a decision, green = already decided):
1. **Upload vs. drawing** (amber/partial) — states what's decided (3 entry methods, auto-save-to-both) and what's still open (typed coordinates, upload UI chrome placement).
2. **Archive-with-multi-AOI** (green/decided) — framed as a correction to give Ryan, not a question: Round 55 already put archive out of scope for this flow.
3. **Multi vs. single-select** (amber/needs decision) — the one genuinely live tension: Round 67 said no batch UI is needed; Round 69's auto-create idea needs multi-AOI detection as a signal, which un-shelves that same batch-list concept. Flagged as the one thing to actually settle on the call.

**Real Figma bug hit and fixed**: the open-questions card body text was given a hardcoded width (`CARD_W - 40` = 1748) that didn't match the actual resolved width of its FILL-sized parent column (1734/1736px) — overflowed into the auto-layout card's clipped edge, cutting a word mid-letter ("Projec" / "t" split across lines). **Fixed by resizing each text node to its parent's real post-layout `.width`** read directly off the live node, rather than hand-calculating from padding/gap constants — a reusable lesson: don't hand-derive a wrapping text node's fixed width from the surrounding padding math, read the actual resolved container width after layout and use that.

**How to apply**: this board is ready to walk Ryan through live. The one thing not yet done: actually having that conversation and recording what gets decided, especially the Round 67-vs-69 batch-UI contradiction in card 3.

## Correction, same day: multi-select card was not grounded in the PRD
Jackson pushed back on the original "Multi vs. single-select" card as unhelpful and asked directly: is multi-select actually in the PRD? Checked the real PRD content (Confluence `2528280577`, archived detail doc `2417754114`, read in full at Round 32) rather than our own design-round notes:

- **The PRD explicitly rules out bulk-assign for Phase 2**, by name: "no relationship between AOIs, no shared provider selection, no cross-AOI optimization" — deferred to Phase 4 (100+ AOIs, still TBD).
- **What IS in scope for Phase 2** is batch *review*: see all AOIs at a glance, confirm the whole set or adjust individually — a materially different thing from bulk-*applying* one setting across AOIs.
- **Round 23's "bulk-configure-then-override is the default pattern"** — the basis for the original card — was Jackson's own design-round framing, not a PRD requirement, and it actually conflicts with the PRD's explicit Phase 2 exclusion.

Rewrote the card accordingly: status changed from amber "NEEDS A DECISION" to red "NOT ACTUALLY IN PRD SCOPE," title and body rewritten to state the PRD's real position and pose the actual open question to Ryan directly — is he proposing pulling bulk-assign forward from Phase 4, or does his "vs. one-by-one today" value comparison still hold under batch-review-only?

**Jackson separately deleted the "archive is out of scope" card** (the second of the original three) directly in Figma while this was in progress — left removed, not rebuilt, per his explicit instruction. The panel now has 2 cards: Upload vs. drawing, and the corrected Multi-select/bulk-assign one.

**Real Figma bug hit fixing the card text, worth remembering generally**: the card's `counterAxisSizingMode` had been set to `'FIXED'` as a side effect of an early `resize(width, height)` call made before real content existed — this permanently locked the card's height at that stale value. When the card's text was later replaced with longer content, the now-taller text silently clipped against the old fixed height (confirmed directly: content needed 119px, card was stuck at 100px) since the card's `clipsContent` defaults to `true`. No visual "overflow" warning — it just truncates text against the frame edge. **Fix**: set `counterAxisSizingMode = 'AUTO'` to let it hug content again. **Lesson**: any frame built with an early `resize()` call for initial layout purposes can silently stop auto-growing forever after — if its content is edited later, explicitly re-check (or reset) its sizing mode rather than assuming it still hugs content.

## Full rewrite into plain language, same day — for posting to the PRD / sending to Yordan
Jackson's direct feedback on the whole deliverable: too jargony to actually send anyone — full of internal round numbers ("Round 23," "Round 67 vs. 69"), insider shorthand, and meta-commentary ("worth asking Ryan directly") that only makes sense to someone who sat in the design sessions. Rewrote every piece of text in both the comparison board and the open-questions panel to read as plain, standalone prose — no round numbers, no internal references, phrased as real questions/descriptions a PM reading cold could follow:

- Board title → "Entry-Point Options for Multi-AOI Tasking" (dropped "For Ryan" + date framing, since this may go to Yordan too, not just Ryan).
- All 4 column titles/connectors/tradeoffs rewritten as plain descriptions of what each option actually does and its real tradeoff, option 2 marked "(likely direction)" in plain text instead of a star glyph.
- Panel title simplified to "Open Questions."
- Card 1 (upload/drawing) rewritten as a direct question with a decided/undecided split, no reference to "the first design sync."
- Card 2 (multi-select) rewritten as a direct question ("Should people be able to select several areas and apply one setting to all of them?") with the PRD's real position stated in plain terms, no "Round 23" reference, framed as a real open question rather than an internal callout.

**Same fixed-height sizing-mode bug caught and fixed proactively** on all 4 board columns (`primaryAxisSizingMode = 'AUTO'`, since columns are VERTICAL frames where height is the primary axis, not counter axis — a different property than the card fix, which was `counterAxisSizingMode` since cards are HORIZONTAL) and both remaining panel cards, before/after the text rewrite, rather than waiting to discover clipping again. **Broader lesson now confirmed twice**: any auto-layout frame built with an early `resize()` call needs its sizing-mode reset explicitly whenever its text content changes later — check `primaryAxisSizingMode` for VERTICAL frames and `counterAxisSizingMode` for HORIZONTAL frames specifically, since it's the wrong one depending on frame orientation.

**Current state**: board and panel are now genuinely shareable as-is — plain language, no clipping, verified by screenshot after the rewrite. Still true from before: the Round 67-vs-69 tension (now phrased plainly as "should we bring bulk-assign forward sooner?") is the one thing that still needs a real decision from the conversation this was built for.

## The actual walkthrough happened, 2026-10-22 2pm call
Ryan confirmed the board/panel are solid — no missing options, ready to show Yordan when he's back. Live decisions from the call:
- **Projects will be added as a 5th entry-point option**: Ryan is sending the latest real Projects mockup for multi-AOI setup/management (AOIs persist and get managed there, then handed to ordering as single or multi-selection). Asya independently reached the same conclusion in her own conversations with Ryan.
- **Multi-select UI leans toward click-to-highlight, not checkboxes** — Ryan/Asya want Projects to feel like a native app rather than a "Web 2.0 form" with an explicit selection-mode toggle. Checkbox stays as the explicit, fully-functional fallback if the native approach doesn't pan out.
- **The Phase 2→4 batch-UI tension needs a value-story, not a shrug**: Ryan agrees Phase 2 alone (no batch) "doesn't deliver value" on its own — wants it framed as a deliberate stepping stone toward real batch value (apply one tasking config/recurrence across several AOIs at once), articulated to Yordan rather than left implicit.
- **New branch point surfaced**: the upload-AOI flow. When a file has multiple shapes, prompt the user (create a Project? save to My AOIs? start multi-AOI tasking?) instead of silently saving everything to My AOIs. Dom may already have related upload-flow mockups.
- **Still genuinely unresolved, not just deferred**: where "add an AOI" lives (left taskbar vs. toolbar vs. on the map itself), and how typed-coordinate entry should work (no PRD spec at all) — Ryan called the entry-location question "huge" but the call never circled back to settle it.
- **Feasibility scores per AOI**: flagged by Ryan as open but likely downstream, not a Phase 2 blocker.

**How to apply**: the deliverable's own open loop (walk Ryan through it) is now closed. The next real gap is the still-unresolved add-AOI-location and coordinate-entry questions above, plus actually building/confirming the Projects-as-5th-option addition once Ryan's mockup arrives.

## 5th option added, 2026-10-23
Jackson supplied the two real screens from Ryan's actual file that this was based on: `1839:13149` ("Zhoushan Port Activity" Project, Areas of Interest tab, 3 real AOIs each with New Image/Existing Images/Analytics row actions) and `1654:8191` (the single-AOI "Order New Image" tasking form that "New Image" leads into, scoped to just that one area).

Added as column 5, **"5 - Project already holds the areas (real mockup)"** — cloned column 2's structure (title/image/caption/image/description) via `clone()` + `appendChild()` onto the real `Options Row` node (`1820:10669`, confirmed as a HUG-sized HORIZONTAL auto-layout frame, so the board and outer frame resized automatically — no manual width math needed), new frame id `1843:11178`. Screenshots uploaded as image fills on the two placeholder frames (`1843:11180`, `1843:11182`).

**One iteration**: the first screenshot initially included Ryan's live yellow design-review annotation callouts (mapbox-thumbnail idea, AOI-toolbar idea, card-style note) baked into the capture, since those are real in-progress comments on his file. Jackson deleted the annotations directly in Figma; re-screenshotted the clean node and re-uploaded to replace the first thumbnail.

Description written to state the honest gap plainly: this real screen already holds multiple areas, but each "New Image" tap only scopes to that one area — confirms there's still no way to act on more than one area at once from here, tying directly back to the still-open multi-select/batch question.

**Board is now 5 real options wide, verified by screenshot.**

## Yordan picks 3 of the 5, 2026-10-27 8am 1:1
Direct continuation — Yordan reviewed entry-point options with Jackson and aligned on **3 priorities**: file upload (GeoJSON/multiple AOIs) — matches options on this board; start from an existing Project — this is Option 5, "Project already holds the areas"; start from My AOIs (saved to org or user profile) — a variant of Option 2's "full handoff to Projects" framing but scoped to My Areas specifically rather than a Project. The "Tab 1" idea (a second tab on the single-tasking flow) was ruled out — complicates single-tasking, progress wouldn't persist after checkout.

Not explicitly addressed in this pass: Options 3 (header dropdown) and 4 (auto-create-on-detect) weren't named as one of the 3 priorities — likely deprioritized rather than rejected outright, but not stated either way. Save-to-project timing (pre- vs. post-checkout) is still open, Yordan leans post-checkout. Full detail in [[project_collection_orchestration]]'s 2026-10-27 round.

**How to apply**: the next build step is finalizing complete flows for the 3 agreed entry points (Jackson's action item, due for a team meeting the same day) — not further iterating on the comparison board itself, which has served its purpose.

## Ryan walkthrough, same day 10:15am — Projects direction PM-confirmed
Jackson walked Ryan through the entry-point designs right after the Yordan 1:1 above. Same 3 entry points held, reframed slightly: Upload from Tasking, Upload from My Areas, Start from Projects (pulling in Ryan's existing real flow). The big news: Yordan confirmed directly (via Ryan) that **Projects is the AOI management layer, no changes needed** — this fully resolves the PM-sign-off gap that [[project_phase2_open_questions_audit]] had flagged as item #2, and Yordan separately liked the cards/layers/tasking/archive flow already built in Projects. Full detail in [[project_collection_orchestration]]'s 2026-10-27 10:15am round.
