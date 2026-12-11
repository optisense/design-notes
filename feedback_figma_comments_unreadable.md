---
name: feedback-figma-comments-unreadable
description: No available tool/API can read Figma file comments — ask the user to paste them instead of trying figma.comments or screenshots
metadata: 
  node_type: memory
  type: feedback
  originSessionId: a7e5a1c3-6994-494d-9a95-30f2e4edc027
  modified: 2026-11-06T19:12:42.361Z
---

There is currently no way to read Figma file comments through any available tool. Don't spend time trying — go straight to asking the user to paste or summarize the comment text.

**Why:** Verified directly on 2026-11-06. Checked three paths, all dead ends:
1. No MCP tool (Figma or otherwise) exposes a "get comments" endpoint for Figma files.
2. `figma.comments` inside a `use_figma` script exists but is an empty stub — `figma.comments.getCommentsAsync()` throws "not a function," and `Object.getOwnPropertyNames(Object.getPrototypeOf(figma.comments))` returns only inherited `Object.prototype` methods, nothing real.
3. `get_screenshot` renders the design canvas only — comment pins are a Figma app UI overlay, not part of the document render, so they never show up in an exported screenshot either.

**How to apply:** When a user says something like "I left comments" or "check the comments on this file," don't call `use_figma` to probe `figma.comments` or take a screenshot hoping to see pins — both are known dead ends. Immediately tell the user you can't read comments directly and ask them to paste the text (or point to specific node IDs/rough locations if the comments are spread across a file).
