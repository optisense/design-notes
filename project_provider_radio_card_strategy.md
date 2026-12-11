---
name: project-provider-radio-card-strategy
description: Ryan's 12/11 question on Tasking/Provider Radio Card vs Forms/Radio Card (own component, replace, or shared slot shell); options, what's done, what's held, corrected reply draft
metadata:
  type: project
---

Ryan's Figma comment (12/11) on the point-based tasking file: the Provider Radio Card is "essentially another version of the radio card" (Constellation `Forms/Radio Card`, node 64:830). Asked: strategy for existing vs new variants, own component vs eventual replacement, whether hover is needed (focus/disabled low priority, he skips them), and suggested a property change to `state` (comment was cut off in the screenshot, so the exact suggestion is unknown). Related: [[project_point_based_tasking]], [[project_screen_archive_completion_priorities]].

**Facts (verified 12/11):** `Forms/Radio Card` = title + description + radio, 6 variants via `Selected` + `Style` (Chakra / Button Left SkyFi / Button Left Legacy / Button Left Hover; hover and legacy already mixed into Style, off-standard). `Tasking/Provider Radio Card` (Staging set 2394:12200) = 3 rows (provider+price, resolution+likelihood, area size+caption), 8 variants = State(Default/Selected) x Area Warning(Off/On) x Likelihood Warning(Off/On). Relatives already in Constellation: `Cart/Payments Radio Card`, `Forms/Checkbox Card`.

**Options:** A own domain component now (precedent: Cart/Payments Radio Card); B fold into Forms/Radio Card as a layout variant (not recommended, bloats an already messy Style prop); C shared radio card shell with a content slot, Provider/Payments/Sensor become thin compositions (best long term, needs Ryan buy-in, touches Sensor Selector + Payments); D replace Radio Card with Provider card (no). **Recommendation: A now, propose C as a follow-up.** Constraint from Jackson: make no shell-level change (border, radius, fills, outer spacing, state model) that a slots refactor would redo.

**Done (Staging, unpublished):** older duplicate set 2393:1692 retired to `.Retired/Tasking/Provider Radio Card` (0 instances in Staging/Screen Archive/CO/Tasking Revamp; point-based tasking file NOT scanned, key unknown, so retired not deleted); 32 exact-match spacing bindings on content frames only; description mentions warnings.

**Corrected claim:** warnings can NOT become booleans (they differ only by text color, error vs warning, which a boolean can't drive), so they stay variants. Do not promise "8 variants down to 2".

**Held:** State/Selected/Hover restructure (need rest of Ryan's comment; standard says Selected boolean + State Default|Hover), checking the live app/code for a provider-row hover state before building one, shell tokens, graduating to Constellation.

**Reply draft (Jackson's voice, no em dashes), still unsent:**
> Good call. My take is we keep it as its own component for now (`Tasking/Provider Radio Card`). It's three rows with price and likelihood, so it's a different shape than the simple title + description Radio Card. Longer term I think the right move is a shared radio card shell with a slot, and Provider/Payments/Sensor become content in it. Happy to propose that separately so it doesn't block point-based tasking. The warnings stay as variants since they're a color change. I'll check the code on hover. Your state suggestion got cut off on my end, what did you have in mind?

**How to apply:** before graduating or reshaping this card, re-check whether Ryan answered and whether the slots shell was approved; if C is chosen, the content frames/warning variants carry over, the outer shell and state model get rebuilt.
