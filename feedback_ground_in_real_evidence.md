---
name: feedback-ground-in-real-evidence
description: "Jackson's correction pattern when a design reference or bug reproduction is fabricated/assumed instead of pulled from real product output or a real screenshot"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 08a1247f-ec5c-4ea8-87d8-8c739b944682
  modified: 2026-09-22T17:58:27.437Z
---

Happened twice in one session ([[project_table_primitive_build]], 2026-09-22 entry): first, asked to include "a simple Markdown table... that actually comes from Rowan," built a fabricated placeholder table with invented data and a guessed "this is what broken looks like" reproduction instead of using real content — Jackson corrected by pulling the actual verbatim Rowan output from the live app himself. Second, after fixing a reported bug, claimed it was resolved based on my own `get_screenshot` render without independently re-verifying against what Jackson was actually seeing in his own client — he then caught a real remaining bug (text bleeding past the gradient fade) from his own screenshot that my own render hadn't surfaced clearly.

**Why**: stale project memory (a 9/11 gap report calling Rowan's table rendering "unstyled, broken in dark mode") had hardened into an assumption about current reality, when the actual live behavior had moved on and was significantly closer to correct — the real gap was narrower (horizontal overflow only) than the assumed one (everything unstyled). Building from the assumption instead of checking current reality produced a deliverable that didn't match what engineering would actually need to fix.

**How to apply**: when a task involves "reproduce a bug" or "show what X actually does," treat any existing description of that behavior (including my own prior memory) as a hypothesis to verify, not a starting fact — ask for or actively pull the real, current artifact (a live screenshot, an actual message, real exported content) before building against it. When a user reports something still looks wrong after a fix, don't assume a same-tool re-render is sufficient proof; the user's own client/screenshot is the actual ground truth, especially for anything involving live app state, caching, or rendering context this tool doesn't fully replicate.
