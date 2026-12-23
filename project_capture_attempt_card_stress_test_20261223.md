---
name: project-capture-attempt-card-stress-test-20261223
description: "12/23 stress test of Ryan's Orders/Item Card/Capture Attempt (Library 6087:1999); findings, Ryan's replies, Width-variant idea, open decisions"
metadata:
  node_type: memory
  type: project
  originSessionId: 4d083eaa-9575-4bdc-aa5b-0435c4510a29
  modified: 2026-12-23T16:34:16.054Z
---

Component: `Orders/Item Card/Capture Attempt` (set 6087:1999 in Constellation Library `Wp2S9zsRL4Xkc6l0G4oqjd`, 6 variants History x Notice). Used as a library instance in the `Details` slot of Progress Section in the Domino's Tracker file (`5ZYt9IG3I6YT2ZXHwgTDs5`, page "Capture Attempt Feedback • Round 02", node 1462:5414). History entries are a separate slot, so "Expanded" only flips the chevron by design.

Stress test lives in section "Stress test: Capture Attempt card (delete me)" `1542:6030` in that Domino's file (17 cases). Findings: Headline is Hug with no truncation inside a Fill row, so long or narrow content is silently clipped (breaks below ~480px; 360px loses the time); empty headline leaves an orphaned "May change" badge; long detail/notice text wraps fine; German/JA/AR/emoji fine (no RTL flip).

Ryan's replies (thread 2057625915): app only shows MAPPED predefined status messages from the PRD, never raw provider text (raw only in Vista), so test the real PRD strings, not silly ones. "History" label can drop or move below the card on mobile. Ryan thinks hug-vs-fill truncation is a Figma limitation.

I verified: hug+truncate does NOT shrink; fill+truncate works but pushes the tag to the far edge on short titles; hug+max width works only at a fixed cap. Proposed: add a `Width` variant (Wide=Hug / Narrow=Fill+truncate, History below card), 6 -> 12 variants, plus Ryan's dev note (`flex: 0 1 auto; min-width: 0`, tag `flex-shrink: 0`).

**Why:** [[feedback_ask_before_constellation_changes]] applies, the variant is a Constellation edit and not yet approved.
**How to apply:** open items are building the Width variant (needs Jackson's OK), pulling real PRD status strings to test, and a reply to Ryan (draft given in chat, not posted).
