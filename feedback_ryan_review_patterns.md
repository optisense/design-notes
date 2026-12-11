---
name: feedback-ryan-review-patterns
description: "Recurring patterns in how Ryan Arnaudin reviews Figma mockups — realistic-or-obvious placeholder content, structural (not just content) similarity to existing features triggers 'looks like X' pushback"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 775f764f-08e2-4ab9-9068-f925aeb58678
  modified: 2026-09-25T21:16:51.714Z
---

Two related patterns worth anticipating before Ryan reviews a mockup, both surfaced on the Manage Memories screen ([[project_rowan_admin_settings]], 2026-09-25):

**1. Placeholder content must be realistic or obviously fake — never ambiguous.** His exact framing: *"Content placeholders should either be realistic or obvious placeholders ('Topic A' / 'Image X' / 'Project 123'), not ambiguous or out of place content."* Content that's plausible-but-generic reads as a real design decision he then has to untangle from the actual UI question.

**2. He reacts to structural similarity to an existing feature even when the content is accurate.** He flagged the Manage Memories list as "too much like chat history" — not because the memory sentences were wrong (they were genuinely distilled facts, not chat transcript lines), but because the screen reused chat history's exact structural convention (same Today/Yesterday/Last-7-days time grouping). His worry: engineering will assume it's the same feature reskinned and ask the same questions again. The fix that actually addressed this wasn't better copy — it was changing the *container* (e.g. moving toward topic-based grouping instead of time-based).

**How to apply**: before showing Ryan a mockup, check both axes separately — is the content itself realistic/obviously-placeholder (not in an uncanny middle ground), and does the overall structure/grouping visually reuse an existing feature's convention in a way that could be mistaken for it. A "yes the copy is accurate" defense doesn't land if the structural complaint is really what's bothering him — listen for which one he's actually pointing at before responding.
