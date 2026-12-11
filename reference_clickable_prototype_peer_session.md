---
name: reference-clickable-prototype-peer-session
description: "A peer Claude session named 'Figma designs to clickable prototype' maintains a coded clickable prototype (claude.ai Design-canvas Artifact) synced from the Collection Orchestration Figma file — how to reach it and what it needs to stay in sync"
metadata:
  node_type: memory
  type: reference
  originSessionId: 4312469b-223a-4154-aec5-a1b61780571e
  modified: 2026-11-05T21:06:06.145Z
---

There is a long-running peer Claude session (visible via `ListAgents`, named **"Figma designs to clickable prototype"**) whose job is to keep a coded, clickable prototype in sync with the [[project_collection_orchestration]] Figma file (fileKey `VoE2GKSPRffYrw8ZUsF24i`). It builds a single-page interactive app as a claude.ai **Design (canvas)** Artifact type — one `project/Main.dc.html` file driving all screens/states via JS state, not separate static artboards per screen.

**Artifact URL** (as of 2026-11-05): https://claude.ai/artifact/6PwYBXHwtiADFLfnyCnRnJ ("Collection Orchestration Flow 1"). Use `Artifact` tool `action: "read"` / `list_files` / `read_file` with this URL to inspect its current `project/Main.dc.html` and `project/canvas.json` directly — faster and more reliable than trying to interact with the live canvas via the Chrome browser tools (clicking the canvas's own "PLAY" button and interacting with its embedded preview did not respond reliably to browser automation in testing).

**How to reach it**: `SendMessage` with `to: "Figma designs to clickable prototype"`. It responds asynchronously as a `<cross-session-message>` in a later turn.

**What it needs from you to stay accurate** (learned the hard way across several sync rounds):
- Exact current Figma node IDs, every time — don't assume it remembers prior IDs are still valid. The Exploration 2 section was moved from the Sandbox page to the "🚧 Phase 2: Multiple AOI" page mid-project (2026-11-05), which silently invalidated every node ID it had cached.
- Explicit plain-language description of the underlying interaction/data model. Figma's own native prototype links in this section are extremely sparse (confirmed: only ~2 real screen-to-screen reactions among ~99 total interactions in the whole section, the rest are hover tooltips and radio-dissolve states) — it cannot discover "what's clickable and where it leads" from Figma prototype wiring alone, and will otherwise reconstruct a plausible-but-wrong flow model (e.g. it once built a shared "exception slot" workaround instead of giving each AOI independent status, because nothing in Figma told it AOIs needed independent state).
- When something looks visually wrong in the prototype, a specific screenshot + which screen/state helps it far more than a general description — it generally can't get hands-on with its own rendered canvas either.

**How to apply**: before delegating a new round of Figma changes to it, re-verify current node IDs yourself first (don't trust IDs from an earlier conversation turn), and write the spec as if briefing someone with zero Figma access — describe states, transitions, and conditions in words, not just "match node X."
