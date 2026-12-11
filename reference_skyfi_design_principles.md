---
name: reference-skyfi-design-principles
description: "SkyFi's 7 design principles (Confluence PD space) — shared values for design decisions, distinct from [[reference-skyfi-design-process]]'s workflow mechanics"
metadata: 
  node_type: memory
  type: reference
  originSessionId: 63e2dbfc-95f2-4616-9e80-2018b3a8aac8
  modified: 2026-08-25T14:18:49.501Z
---

Source: "SkyFi Design Principles" (Confluence PD space, page `2010873857`, https://optisense.atlassian.net/wiki/spaces/PD/pages/2010873857/SkyFi+Design+Principles, owner Ryan Arnaudin, last modified 2026-05-04, next team review scheduled October 2026). These are shared values, not rules — meant to complement (not duplicate) the Engineering Principles doc; each explicitly maps to a mirrored eng principle or company value where one exists.

## The 7 principles
1. **Speed is the Strategy** — ship to learn; most decisions are reversible, so bias for action, scope to ship, unblock yourself, cut process that doesn't accelerate. (Mirrors eng "Speed" / company "Kill the chain.")
2. **Rapid Validation** — design is the hypothesis, usage is the experiment; ship an 80% solution and iterate on real signal rather than polishing in isolation; stay close to customers (analytics, support threads, user talks); park good-but-off-scope ideas in a Figma "future" section instead of losing them. (Mirrors eng "Agility.")
3. **Clarity** — every screen should be immediately understandable; default to established patterns, simplify relentlessly, design for both new and power users (SkyFi spans gov/enterprise/commercial), communicate without leaving things implied.
4. **Design for the System, Not Just the Screen** — check what exists before building new; make new things reusable; ask if it holds up across white-label/gov/SIP contexts; invest in the system as you go. (Mirrors eng "Ownership"/"Be a Janitor.")
5. **Advocate for the User, Shepherd the Process** — lead with the user problem before the solution; back it with evidence (research, analytics, support tickets, power users); share work early/often (open Figma files, link in PRDs, post Slack updates); proactively create alignment rather than waiting for it; help shape the roadmap, don't just receive briefs. (Mirrors eng "Proactiveness.")
6. **Feedback Is a Gift** — give feedback proactively and specifically (name the problem, suggest a direction, not "this feels off"); be direct but assume good intent; feedback flows in every direction regardless of role/title. (Mirrors eng "Courage.")
7. **Stay Curious, Leverage the Best Tools** — be an AI super-user across the design workflow (research/ideation/copy/prototyping); experiment and share what works; craft/taste/judgment still matter, tools amplify them rather than replace them. (Mirrors eng "Embracing AI.")

## How they're meant to be used
- In design reviews: cite a principle by name when giving feedback ("this feels like it violates clarity").
- In prioritization: lean on #1/#2 to cut scope with confidence.
- In cross-functional work: #5 is your operating mode.
- In critique: #6 — be specific, direct, assume good intent.
- Onboarding: read alongside the Engineering Principles doc on day one.
- When stuck: principles will sometimes conflict on purpose — the conversation about which one wins in a given context is the point, not a failure of the framework.

## Autonomy vs. alignment (the meta-guidance for resolving conflicts)
- **High autonomy** (move fast, share on normal cadence): execution details, visual choices, component usage, standard copy, small-scope decisions.
- **Check in** (share early, get input, then move): new patterns that cascade/affect the system, scope changes, anything touching another team's work.
- **Align before acting**: strategic direction, new product areas, breaking design-system changes, cross-portfolio decisions, disruptive discoveries.
- Default to sharing early when unsure which mode applies — a quick gut-check is cheaper than redoing work. Autonomy zone expands with trust/context over time.

How to apply: use this when Jackson is weighing a design tradeoff, justifying scope-cutting, or giving/receiving critique — cite the specific principle rather than paraphrasing generically. Keep this distinct from [[reference-skyfi-design-process]] (the lifecycle/handoff mechanics) — principles are *why*, process is *how*.
