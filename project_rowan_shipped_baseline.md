---
name: project-rowan-shipped-baseline
description: "What's actually shipped in Rowan today (Figma node 0:1, \"Initial Release · ESRI Milestone\") — UX structure, known bugs, and open questions from the design audit"
metadata: 
  node_type: memory
  type: project
  originSessionId: 5027bea0-1a6d-41f0-a906-4d5b47a26623
  modified: 2026-09-08T13:44:44.989Z
---

Read 2026-09-08 via deep pass over Figma file "Rowan in Commercial" (fileKey `iMCMHXCIhInH1D1DEb0bYu`), page 0:1. See [[reference-design-system-rowan-feature]] for the component/token layer and [[project-rowan-v2-exploration]] for the forward-looking page that builds on this baseline.

## Shipped structure (as designed)
Full-screen dark takeover (+ slide-in sidecar variant), entered from the persistent left nav rail. Loop: **Welcome screen** (greeting + single omnibox input + "Try Asking" pills + "Know What You Need?" shortcuts [Task a New Image / Explore Existing Images / View My Orders] + "Pick Up Where You Left Off" history-aware cards) → **Chat view** (thinking-state accordion → formatted assistant response with inline result cards/carousels, action buttons, expandable sources) → thumbs up/down → History drawer (slide-out, grouped Today/Yesterday/Last 7 Days) to revisit past sessions. Minimized state collapses to a small tab (currently a 4-point-star icon, under review — RESIN feedback said users didn't recognize it as chat).

Typography is precisely specified (20px/24 header, 16px/24 body, 16px between paragraphs, 32px between chat bubbles, etc.) and mostly settled, unlike the newer explorations.

## Origin & audit findings
The whole shipped UI is inherited near-verbatim from **RESIN** (SkyFi's gov/defense product) — a dedicated audit section (14:23745, all sticky notes, no frames) is essentially the "commercialize this" punch list:
- Welcome experience "needs a full overhaul for commercial" — tailored to TacSRT/gov needs, not commercial
- Branding unsettled: the 4-point-star logo is a generic UI-kit asset, not designed in-house — Marketing (Whitney) wants it locked down
- Mode-transition animations (immersive ↔ sidecar ↔ minimized) flagged as "abrupt and shocking"
- History drawer: needs a "History" title (currently dominated by "New Chat" label), edit UX should prepopulate the input, delete-modal positioning is broken
- "Actions as text responses" called "bare bones... see Claude" as the bar to hit

## Real bugs spotted (not design decisions)
- The "Know What You Need?" label renders as **"KNOW WHAT YOU NEED?NEED?"** (duplicated suffix) in the shipped Welcome frame — worth flagging to eng, this is a defect not an intentional string.
- Delete-conversation modal positioning is broken (per audit sticky).

## Open questions still live in this baseline
- Nav-overlay vs. dock: should Rowan overlay the left nav entirely instead of docking beside it, "to maintain a more focused (and scalable) solution"?
- Minimized-state icon: keep the 4-point star or switch to a chat-bubble icon?
- Thinking state: show in-progress step text, or just an animated chevron?
- Action inventory: "What actions will we be exposing?" — not enumerated yet.

## Connection to home-screen inline-actions work
Rowan's own Welcome screen already has a "Know What You Need?" / "Pick Up Where You Left Off" pattern — functionally the same idea as the inline home-screen tile cards from [[project-rowan-home-integration]] (insights pulled from order/AOI history + CTA), just surfaced inside the chat takeover instead of on the home screen. **Not yet decided**: should the home-screen inline actions duplicate this pattern for users who don't want to open Rowan, or feed into it (home-screen CTA deep-links into this exact Welcome screen with context prefilled)?
