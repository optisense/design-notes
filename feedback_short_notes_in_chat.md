---
name: feedback-short-notes-in-chat
description: "Jackson wants short notes (e.g. a quick Slack/message note to a colleague) written directly in chat as plain text, not published as Claude Docs artifacts that open in browser, unless he explicitly asks for a doc"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: c20e1b0d-5e59-4c49-8f71-b6ce39b3da76
  modified: 2026-09-23T14:35:06.022Z
---

2026-09-23: after asking for "a short note to Ryan" about the Customizer RBAC gap, Jackson said: "I want these notes to be very short and do not open in browser, just write them here unless prompted otherwise."

**Rule:** when asked for a short note/message to send to someone (Slack message, quick email, a colleague note), write it directly in the chat response as plain text. Do not create a Claude Docs artifact or open anything in the browser for this by default.

**Why:** a short note doesn't need a persistent doc/link — it adds friction (an extra open-browser step) for something meant to be copy-pasted somewhere else quickly.

**How to apply:** default to inline chat text for short notes/messages. Only use Artifact/Claude Docs when Jackson explicitly asks for a doc, page, or something with a link he can share — not just because the content nominally "has an audience." If unsure whether something counts as a "short note" vs. a real document, keep it short/inline unless he's asked for a shareable page.
