---
name: feedback-figma-dont-delete-without-full-scope-check
description: "Jackson corrected a deletion mid-cleanup (2026-10-02): verified-zero-consumers isn't the same as 'safe to delete' when the component may be needed for the Screens Archive going forward, not just its current consumers"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 20075557-bb22-4102-9560-cfa633678fbe
  modified: 2026-10-05T13:28:31.353Z
---

During the Ryan punch-list cleanup (see [[project_constellation_ryan_punchlist_cleanup]]), deleted `Filter Header` and `Time/Timezone Display` after confirming zero live consumers anywhere (Constellation, Staging, Screen Archive) — correct by the established orphan-check standard, but Jackson immediately said "do not delete the header and timezone display, these need to exist for the screens archive."

**Why this wasn't actually a process failure, but is still worth a named rule**: zero-current-consumers is necessary but not sufficient for "safe to delete" when a component may be needed for *future or planned* archive/reference work that isn't yet reflected in any live instance. Jackson didn't explain the specific archive need, and it turned out — after Ryan's follow-up comment and more discussion — the real resolution was still "delete Filter Header for good," just reached through an explicit confirm step rather than a unilateral deletion, even with a clean orphan check in hand.

**How to apply**: when deleting a component that's part of an active, ongoing design-system conversation (not an old clearly-dead one from a prior session), treat a clean orphan check as grounds to *propose* deletion, not to execute it silently — especially right after the user has been actively discussing or just finished building something that touches it. If the user says "don't delete, we need this," restore it first and ask what the real requirement is, rather than re-arguing the orphan-check result. The eventual answer may still be "delete it" once the actual need is clarified (as it was here) — the lesson is about sequencing the confirmation, not about the orphan check being wrong.
