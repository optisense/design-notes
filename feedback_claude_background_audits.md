---
name: feedback-claude-background-audits
description: "Jackson values Claude most for well-scoped, multi-step audit/update tasks he can hand off and walk away from, not just single lookups"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 63e2dbfc-95f2-4616-9e80-2018b3a8aac8
  modified: 2026-09-10T20:52:47.298Z
---

On the 2026-09-10 design sync (see [[project_design_system_audit]]), Ryan asked Jackson directly how much Claude has been helping with the Constellation audit work. Jackson's answer, verbatim in spirit: "Claude is super helpful in a lot of ways... every once in a while it pisses me off when it doesn't do what I tell it to do or pulls the wrong thing, but for the most part it's a lot faster than going manually on everything." The concrete example he gave: **"I can just have it run a task — essentially, at this point I can just ask it to audit all the text styles on these and just update them as it goes, and then it'll just do it for me while I'm doing something else."**

**Why: Jackson's mental model of the value here is specifically the hand-off-and-walk-away pattern** — give a well-scoped, repetitive audit/update task (e.g. "check every component on this page against the live app and fix what's wrong") and let it run to completion without needing to babysit each step, not just quick single lookups. Ryan's own reaction ("I think that's one thing we didn't have the first time through... before the Claude desktop app or Claude Code") frames this as a genuinely new capability relative to how the design-system work was done previously.

**How to apply:** when Jackson hands over a broad, multi-part design-system audit or cleanup task (e.g. "check X against the live app," "make sure everything uses real components," "update these text styles"), default to actually working through it end-to-end autonomously — verifying against real sources (live app, Constellation) as needed — rather than pausing frequently to check in on each sub-step, since that autonomous execution is the specific thing he values and has described positively to his own team. This validates the working pattern already used throughout this session's Figma audits (Tasking components, Timezone Selector build, etc.) — keep doing it that way by default for this kind of request.
