---
name: project-individual-to-org-states
description: "Ryan's 2026-10-02 Slack comment: full punch list of missing eligibility/post-submission/rejection states for Individual→Org transition; PRD-verified and 5 of 7 confirmed states built same day. 10/20: Withdraw flow + Rejected detail screen dropped (tile stays, repoints to Support), Pending tile now enabled+clickable into status popup, open-orders blocker removed — Jackson's Figma update is the open action item"
metadata:
  node_type: memory
  type: project
  originSessionId: a4a25bd0-dfec-463f-b807-703748f0533e
  modified: 2026-10-20T17:24:55.522Z
---

Continues [[project_individual_to_org_transition]]. Ryan Arnaudin, Slack, 2026-10-02 10:36am/10:38am: "the various states for individual-to-org need to get fleshed out. Happy path looks good but there are a million things that can derail the process before or after submission." He attached a punch list (his own pass, offered as reference/starting point, not a final spec) plus items he separately identified.

## The punch list, verbatim grouping
**Eligibility-check states:**
- Loading state while the check runs
- Blocked: fixable by the customer (orders in progress, active trial or subscription), with a specific next step
- Blocked: needs Support (analytics orders, unsupported resources, Individual Pro), with Contact Support
- Blocked: free or public email domain
- Blocked: domain conflict or existing membership (copy must not reveal another Org)
- Contact Support handoff, with the blocking category prefilled
- Error state if the check itself fails

**Post-submission states:**
- Withdraw request, plus a confirmation step **(decision needed)**
- Withdrawn state, back to the + entry
- Needs attention: re-check failed because of new activity **(decision needed)**

**Rejected states:**
- Rejected tile with a text label
- Rejected detail: no Org was created, plus Contact Support
- Dismiss or clear the tile, and the resubmission rule **(decision needed)**

## How this maps onto what already exists
Most of the blocked-state *categories* already match the existing messaging taxonomy decided 2026-09-30 (3 patterns: self-correctable/orange, wait-it-out/blue, support-required/red — see [[project_individual_to_org_transition]]'s "Resolution" section):
- "Fixable by the customer (orders in progress, active trial/subscription)" → self-correctable, **but note**: "orders in progress" previously lived under wait-it-out (time-resolvable, resolves on its own) in the existing taxonomy, not self-correctable (customer action required). Ryan's phrasing groups it under "fixable by the customer" — worth clarifying whether he means the customer can actively do something about in-progress orders, or whether this is actually wait-it-out miscategorized in his quick pass. Don't assume either way, confirm before building.
- "Needs Support (analytics orders, unsupported resources, Individual Pro)" → support-required, matches exactly.
- "Free or public email domain" → self-correctable, matches exactly (this was the taxonomy's own original example case).
- "Domain conflict or existing membership" → support-required per the 2026-09-30 fold-to-3-categories decision (this is the case that used to have its own dedicated purple "ask-your-admin" pattern, retired in favor of folding into support-required to match the PRD's own grouping verbatim).

**Real gap, not yet resolved anywhere**: the actual messaging-taxonomy example screens (`65:572`, `65:1207`, `66:754`, `66:1032`, `66:1310`, `65:1089`) no longer exist in the Figma file — deleted at some unknown point, confirmed via full-page search in the 2026-09-30 session. So the 3-category decision is currently memory-only, not reflected in any Figma screen. Rebuilding these (now informed by Ryan's more specific real-world scenarios: orders-in-progress, active trial/subscription, analytics orders, unsupported resources, Individual Pro, free/public domain, domain conflict) is likely the right starting point before tackling the genuinely new states below.

## Genuinely new states, not covered by anything built so far
- **Loading state during the eligibility check** — nothing exists for this; the happy path jumps straight from "+" trigger to the submission form, with no visible checking/validating moment in between.
- **Error state if the check itself fails** (distinct from a *result* of "blocked" — this is the check mechanism failing, e.g. a network/backend error) — not designed.
- **Contact Support handoff with the blocking category prefilled** — the existing blocked-state screens have a "Contact Support" CTA, but no handoff/prefill screen exists showing what that actually opens into.
- **Withdraw request + confirmation step** — nothing built. Real product decision needed first: can a customer withdraw a Pending request at all, and if so does it need a confirm-you're-sure step (likely yes, given the "no color-only/one accidental click" rigor elsewhere in this PRD), and what's the resulting state (does it go straight back to neutral "+", or does it log the withdrawal somewhere)?
- **Withdrawn state, back to the + entry** — depends on the above decision; implied answer is "yes, returns to neutral," but not confirmed.
- **Needs-attention: re-check failed due to new activity** — real product decision needed: this implies eligibility can be *re-evaluated* after initial submission (e.g. customer starts a new order while Pending, invalidating a previously-passed check) — does this auto-reject the request, pause it, or surface a new semi-blocked "needs attention" state the customer must act on? Not addressed anywhere in the PRD excerpts logged so far.
- **Rejected tile with a text label** — the existing taxonomy has rejection-adjacent *blocked* states, but no actual post-Ops-rejection tile/card has been designed (the Pending-state sidebar work from 2026-09-30 only covers Pending, not Rejected).
- **Rejected detail screen**: "no Org was created, plus Contact Support" — net-new.
- **Dismiss/clear the rejected tile + resubmission rule** — real product decision needed: can a customer immediately resubmit after rejection, is there a cooldown, does dismissing the tile require the same one-Pending-request-at-a-time rule to reset? The PRD's "one Pending request per customer" rule (already built into the Option-B Pending sidebar work) implies resubmission after Rejected should be straightforward, but this isn't explicitly confirmed anywhere yet.

## Three decisions Ryan flagged as explicitly open, not design calls to make unilaterally
1. Withdraw-request confirmation step — exists or not, what it says, what happens after.
2. Needs-attention re-check-failure handling — auto-reject vs. pause vs. new actionable state.
3. Rejected-tile dismiss/resubmission rule — cooldown, immediate resubmission, or something else.

**How to apply going forward**: these three need either a PRD check (Asya may have already answered them in a version newer than the 2026-09-30 reread logged in [[project_individual_to_org_transition]]) or a direct decision from Jackson/Ryan before the corresponding screens can be built — don't invent plausible-sounding product logic for these three specifically, unlike the more straightforward visual-design gaps above.

## PRD check before building (2026-10-02) — Jackson's "are these required by the prd?"
Before building Ryan's list wholesale, Jackson stopped me mid-build and asked whether it was actually PRD-required. Checked the real PRD (Confluence page 2421751809, "DRAFT: Individual to Organization Transition") directly rather than trusting Ryan's list as spec. Result: the PRD confirms Loading, Error (ambiguous), Contact Support handoff, and the Rejected states. It does **not** mention Withdraw/Withdrawn or Needs-attention at all, and Needs-attention actually **contradicts** explicit PRD language that nothing changes while a request is Pending. **Lesson, reinforced**: a stakeholder's own punch list (even a well-intentioned one, explicitly offered "as reference") is not the same as a spec — check the actual PRD before treating any single item as a requirement, especially before building net-new screens.

## Outcome (2026-10-02) — 5 screens built in the Individual-Org file (`0DfP4O5oWt8xge3OjfHds2`), page ` ↳ Sandbox` (`1:2`)
All clone the existing blocked-pattern template structure (`Create Organization Card`: Header/Body/Footer), built in x-progression starting at `x:0,y:6800`:
1. **Loading** — `Individual — Eligibility Check (Loading)` (`252:1007`) — `Inline Progress Spinner` + "Checking eligibility", no footer.
2. **Rejected sidebar tile** — `Individual — Option B (Sidebar Rejected State)` (`254:1007`) — clone of the Pending sidebar frame (`161:1128`), Badge swapped solid-orange→solid-red, text "REJECTED" on both the row badge and workspace-switcher popover badge.
3. **Rejected detail** — `Individual — Rejected (Detail)` (`255:1179`) — red `Icon/Lucide/circle-x`, "Your request wasn't approved" / "No Organization was created, and your individual workspace is unchanged. Contact Support for more detail on this decision.", single Contact Support CTA (no Cancel).
4. **Contact Support handoff** — `Individual — Contact Support Handoff` (`256:1179`) — `Icon/Lucide/life-buoy`, "We've got the details", new read-only "Category" field (`256:1413`, cloned from the real `Input/SkyFi Input Field` pattern) prefilled "Existing Organization or Pending request", footer Cancel/Continue to Support.
5. **Error state** (flagged exploratory, not PRD-required — see above) — `Individual — Eligibility Check (Error) — Exploratory, not in PRD` (`259:1179`) at `x:4920,y:8700` — neutral-grey `alert-circle` icon (deliberately not one of the 3 semantic colors, since this is a system failure not a business-rule block), "We couldn't check your eligibility" / "Something went wrong on our end. Try again, and contact Support if this keeps happening.", footer Cancel/Try Again.

**Real bug found and fixed while building #4**: both the original Domain field (`28:1847`, inside card `28:1841`) and the new Category field clone had a stale muted-grey text-color override (`r:0.631,g:0.631,b:0.667`) on their Input-state value text, left over from an earlier Disabled→Input state switch that had been logged as "fixed" in a prior session but wasn't fully fixed. The real master (`Input/SkyFi Input Field`, component set key `bd52de1d203ce3ca7d79b3fa9149b3a6bece94e2`, `Type=Default,State=Input`) has the correct near-black color bound to `VariableID:295b274a26df2e0e29f8763fc4035212592c6669/2022:185`. Fixed both instances by rebinding to this variable. **Lesson**: a prior "fixed" note isn't guaranteed complete — spot-check existing instances for leftover overrides when reusing a field pattern, don't assume the earlier fix covered every instance.

**Still open (as of 10/2)**: Withdraw+confirmation, Withdrawn, Needs-attention — all three blocked on the product decisions above, not built. Drafted a Slack note to Ryan (2026-10-02, not yet sent) laying out what's built, the PRD-mismatch finding, and the 3 specific decision questions needed before continuing.

## Ryan's answers (Slack, 2026-10-05) — resolves all 3 open decisions
Ryan confirmed up front: "Those three were my recommendations without direct reference to the PRD, so may not be necessary."

1. **Needs-attention (re-check failure): CUT.** Asya updated the PRD so that orders/resources created while `Pending` (including active work) move with the transition automatically. If anything else fails, it's an Ops problem, not a customer-facing state — the customer just stays `Pending`. No screen needed; don't build this.
2. **Withdraw + confirmation: keep pursuing, but it's Ryan's own recommendation, not spec'd in the PRD.** His case: without it, a customer who submits by mistake (e.g. a typo in the Org name) has no way out. It may also help clear an otherwise "permanent" Rejected state. Ryan suggested a comp (exploratory design) could help make the case to product for adding it to spec — so build this as an exploratory/recommendation screen, same as the Error state pattern (flagged "not in PRD" in the frame name), not as a confirmed-spec build.
3. **Withdrawn state: goes with #2, same caveat (recommendation, not spec'd).** One rule Ryan wants confirmed in the design: **withdrawing lets the customer request again immediately** — unlike Rejected, which blocks resubmission until Ops clears it ("I think, per comment threads" — Ryan isn't 100% certain on the Rejected-resubmission-lock rule either, worth double-checking PRD/Confluence comments before leaning on it hard).

**How to apply**: build Withdraw+confirmation and Withdrawn as exploratory comps (clone the existing template pattern, flag "Exploratory — not in PRD, Ryan's recommendation" in the frame name like the Error state), not as confirmed-required screens. Needs-attention is fully cut, remove from any future punch list.

## Outcome (2026-10-05) — 3 more screens built, Sandbox page, continuing the x-progression after the Error state
All cloned from existing templates (native Figma `clone()`, not rebuilt from scratch) to inherit correct structure/fonts/bindings:
1. **Pending (Detail)** — `Individual — Pending (Detail) — Exploratory, Ryan's recommendation` (`278:3284`) at `x:13120,y:-1426` — cloned from Rejected Detail's single-button-footer template. New entry point surfacing the request's status (nothing like this existed before — the live Pending sidebar tile screenshot confirmed there's currently no click-through/detail view, just a greyed-out disabled row). `Icon/Lucide/clock` recolored to the same neutral variable used by the existing Wait-It-Out example's clock icon (discovered that example already uses a plain neutral clock, not a blue icon — blue in the taxonomy lives elsewhere, not on this icon). Single footer button "Withdraw Request".
2. **Withdraw Request (Confirmation)** — `Individual — Withdraw Request (Confirmation) — Exploratory, Ryan's recommendation` (`278:3522`) at `x:14760,y:-1426` — cloned from the Error state's two-button-footer template (it already used `Icon/Status/alert-circle`, so just recolored the same icon to the orange self-correctable variable instead of swapping components). Cancel / Withdraw Request footer (no destructive/red button variant exists in the Buttons/Button set — confirmed via `componentPropertyDefinitions`, Theme only has "Primary" — so Withdraw Request stays Solid black like every other primary CTA in this file, not a fabricated destructive style).
3. **Withdrawn (Confirmation)** — `Individual — Withdrawn (Confirmation) — Exploratory, Ryan's recommendation` (`278:3765`) at `x:16400,y:-1426` — cloned from the same single-button template as #1. `Icon/Lucide/circle-check` recolored neutral (not green) — deliberately matching the Error state's own logic of using neutral color for a non-judgment outcome, since this isn't a celebratory "success," just a neutral confirmation. Body copy explicitly states the resubmission rule Ryan asked to confirm: "Unlike a rejected request, you can submit a new request right away — no waiting required." Single footer button "Back to Profile."

All copy uses "Acme Aerial Survey" as the example org name — pulled from the real live-app screenshot of the Pending sidebar tile (`161:1128`, on page `0:1` section "Individual - Org Entry Point", NOT the Sandbox page — a correction to this file's earlier note that the sidebar tiles lived on Sandbox; they don't, only the 10/2 exploratory screens do), not fabricated.

**Still true**: these 3 are explicitly framed as Ryan's own recommendation/comp to help make the case to product, not confirmed PRD-required screens — don't present them as spec'd without that caveat.

## Scrim + centering pass (2026-10-05)
Jackson asked for a scrim + centered modal across all these comps — none of the 7 had a backdrop scrim, and the card was positioned at a fixed `x:158,y:252` regardless of its own height, so nothing was actually centered (just visually close by coincidence on some).

**Fix applied to 11 frames total**: all 7 from the 10/2+10/5 build (Loading `252:1007`, Rejected Detail `255:1179`, Contact Support Handoff `256:1179`, Error `259:1179`, Pending Detail `278:3284`, Withdraw Request `278:3522`, Withdrawn `278:3765`) plus the 4 original taxonomy examples (Self-Correctable `68:4472`, Wait-It-Out `68:4597`, Ask-Your-Admin `68:4721`, Support-Required `68:4846`). Used the real design-system component **`Overlays/Scrim`** (`Type=Default, Background=True, Background blur=False` variant), resized to the "Frame 2" map-container's dimensions (936×1024) and inserted between the map image and the card — not the sidenav/profile panel, matching this file's existing convention that the modal only dims the main content area, not global nav. Card centered via `x=(936-cardWidth)/2, y=(1024-cardHeight)/2` computed per-card (heights vary by content).

**Found already correct, left alone**: `202:6761` ("Request an Organization — Modal Overlay, Full Screen") already had its own raw `Scrim` rectangle (50% black, full 1440×1024) and was already centered — a true full-screen modal variant, different convention from the Frame-2-only pattern used everywhere else. Don't "fix" this one if revisited later.

**Gotcha hit**: re-parenting (`appendChild`) the Self-Correctable card to fix z-order caused its cached frame height to self-correct from a stale 362px to its true content-fit 341px — visually verified fine (nothing clipped), just a stale-auto-layout-cache quirk surfaced by the reorder, consistent with [[feedback_figma_autolayout_reorder_gotcha]]. Worth a fresh re-measure (not trusting an old recorded height) if this happens again elsewhere.

**Still open**: copy across all these frames needs to go through the UI copywriter plugin — Jackson is running that himself since I have no API path to invoke an installed Figma plugin. Full text-node-id inventory (header titles, headlines, body copy, button labels) for all 7 was handed off in-chat on 2026-10-05; the 4 taxonomy examples' text wasn't inventoried yet if that's still needed.

## Full-frame scrim attempt → pivot to simplified flat pattern (2026-10-05, same day continued)
Jackson asked for the scrim to extend across the *whole* frame (sidenav + profile panel too, not just the map/"Frame 2" area). This led to a long, costly debugging session — full technical writeup saved separately in [[feedback_figma_autolayout_clipping_and_absolute]] (auto-layout flow-cell clipping + ABSOLUTE-positioning-often-doesn't-render in this bridge). Eventually got full-frame dimming working by finding the *actual* rendering panel was nested one level deeper than assumed, and switching that one frame to `layoutMode: NONE`.

Then asked to re-center the card on the *full* frame (not just the map area) — ran into the same clipping wall (card partially overlapped/clipped crossing into the chrome's auto-layout cell), confirmed unfixable without the ABSOLUTE escape hatch that doesn't reliably render here.

**Resolution Jackson chose**: looked at an existing simpler pattern in the file (`218:1044`, "Request an Organization — Modal Overlay, Full Screen — Option B") — just a flat `layoutMode: NONE` frame containing a plain `Scrim` rectangle (1440×1024, black @ 50%) and the card, both trivially centered with no chrome at all behind them. Confirmed as the right call: sidesteps the whole clipping problem, matches an established pattern, and the "workspace stays usable" message is already in the copy anyway. **Rebuilt all 11 frames on this pattern** (stripped to just `Scrim` + `Create Organization Card`, both children perfectly centered via `(1440-w)/2`, `(1024-h)/2`).

## Moved to First Pass Flows, backdrop added back in (2026-10-05, later same day)
Jackson moved/duplicated all 11 frames from Sandbox to the **First Pass Flows page** (`0:1`), grouped under a new Section **"Error States"** (`273:8318`). New node IDs (old Sandbox IDs no longer apply for the canonical versions):

| Screen | New node ID (First Pass Flows) |
|---|---|
| Self-Correctable | `273:5605` |
| Wait-It-Out | `273:5731` |
| Ask-Your-Admin | `273:5856` |
| Support-Required | `273:5982` |
| Loading | `273:6135` |
| Rejected (Detail) | `273:6257` |
| Contact Support Handoff | `273:6382` |
| Error | `273:6509` |
| Pending (Detail) | `273:6635` |
| Withdraw Request | `273:6760` |
| Withdrawn | `273:6886` |

These moved copies still had the *old* pre-flat-pattern chrome (Jackson had copied them before the flat-pattern rebuild), so the flat-pattern conversion was redone on these new IDs too.

**Then Jackson asked for realistic content back behind the scrim** — not flat grey, but the real entry-point screen (`202:7012`, "Individual — Option B (Profile Settings Entry Point)") visible and dimmed underneath, so you can see what it's covering. Final structure per frame, 3 children in this z-order: **`Entry Point Backdrop`** (a full `clone()` of `202:7012`, self-contained with its own internal auto-layout — don't reach inside it) → **`Scrim`** (plain rectangle, dims the backdrop) → **`Create Organization Card`** (centered on top). This is now the canonical pattern for all 11 "Error States" frames on First Pass Flows. The Sandbox originals (`1:2` page) were left as-is, not cleaned up — may still have the older flat-only version, don't treat Sandbox as current.

**Diagnostic lesson confirmed live**: when Jackson reported frames looking "just grey" (card missing) even after a hard refresh, all node data and fresh MCP screenshots showed correct content throughout — turned out to be Figma's Section zoomed-out preview thumbnail lagging behind real edits. Resolved by having him zoom all the way into one frame directly, which forced the real content to render. See [[feedback_figma_autolayout_clipping_and_absolute]] for the general "don't assume cache, ask them to zoom in on the Section" playbook.

**Still open**: UI copywriter plugin pass on all 11 (per the 10/5 earlier note) — unclear if Jackson has now run it across these First Pass Flows copies specifically (some copy, e.g. the Error frame's "Eligibility check failed" / Withdraw's "Are you sure you want to cancel this tasking request?", already showed updated wording mid-session, suggesting the pass was at least partly run). Don't assume all 11 are done — spot-check copy against the plugin's expected voice before treating as final.

## Session 2026-10-13: Billing Merged frame fixes, Rejected sidebar tile built, Withdraw flow invalidated, full flow audit disputed
Dense session, direct implementation plus one disputed audit. Continues [[project_individual_to_org_transition]].

**Billing Merged frame (`360:3175`) structural fixes:**
1. Ryan flagged "stacked frames look odd in Figma view" — the backdrop screen (`360:3126`) and the overlay (scrim+card) were two separate top-level frames sitting exactly on top of each other on canvas. Fixed by moving the backdrop into the overlay frame as its first child (renamed "Entry Point Backdrop"), matching the canonical single-frame pattern from the Error States section. Also set `clipsContent = true` to match that pattern — this caught a stray leftover card (`386:6426`) parked off-canvas at x=-5352 that was bleeding into the screenshot bounding box.
2. The backdrop's own sidebar (`360:3129`) was stale — missing the ORGANIZATION/Create-an-Org section entirely (predates that addition). Replaced with a clone of the canonical accurate sidebar (`202:7015`).

**Rejected sidebar tile built from scratch** (didn't exist — the one referenced in old memory, `254:1007`, is gone, same unexplained-deletion pattern hitting this file repeatedly). Jackson pointed to an existing duplicate of the Pending sidebar tile (`514:11209`, sitting directly left of a duplicate Rejected Detail screen `514:11452`) as the base. Built: swapped both badges (row + workspace-switcher popover) from solid-orange PENDING → solid-red REJECTED via `setProperties({'Chakra Color':'red', 'Label#1204:25':'REJECTED'})`, added back a trailing chevron-right (Pending's row deliberately has none — dead end — but Rejected now has a real destination), and **wired real Figma prototype reactions** (`node.setReactionsAsync`, `ON_CLICK` → `NAVIGATE`, DISSOLVE 0.2s) both forward (row → Rejected Detail) and back (Detail's back-arrow → tile) — first use of actual click-through prototyping in this file, previously just static positioned frames. Also swapped `514:11452`'s own backdrop sidebar row (still showing plain "Create an Organization") to match, via the same clone-and-swap technique.

**Why this screen gets seen at all (answered Ryan's "when would a user see this" comment on Rejected Detail):** re-read the PRD's Notifications section directly — rejection fires an async customer notification ("privacy-safe reason, confirms no Org activated, next action") at decision time since Ops review happens later in Vista, not live. In-product, the sidebar tile is what silently updates in the background; the customer only sees it on their next visit. Confirmed Ryan's "first revisit after being denied" guess as correct.

**Contact Support Handoff (`273:6382`) — Ryan's "what does this connect to, competing with item to the left" comment:** this screen is meant to be the shared destination for every blocked/rejected screen's "Contact Support" CTA (category field text just swaps per origin), not a competing parallel screen. But there's a real unresolved conflict underneath: the PRD (re-read, line ~108) explicitly describes a **prefilled** Support ticket ("request ID + category Change or cancel Organization request"), while an earlier 10/8 Product Weekly note in [[project_individual_to_org_transition]] says "Support link routes to Zendesk with NO pre-populated referral data." Not reconciled — flagged to ask Asya/Ryan directly rather than guessed.

**Withdraw flow is now confirmed dead, not just unconfirmed** — Asya's reply (Figma comment, 2026-10-12/13, 👍'd by Ryan): *"In Vista we can't just discard request (=withdraw) so I'd contact support."* Her two options: remove the Withdraw button entirely, or keep a button that routes straight to Contact Support with no confirm-step/success-state. This **invalidates** the Withdraw Request (Confirmation)/Withdrawn (Confirmation) screens as built (they depict a self-serve discard Ops literally cannot perform) — not "still exploratory," actually ruled out. Not yet acted on (Jackson hasn't picked remove-vs-redirect yet).

**Full flow audit run on the "Individual - Org Flow" section (`1:2305`), cross-checked against PRD — Jackson disputed the accuracy of a lot of it ("I don't think a lot of these are correct"), did not specify which findings were wrong.** Record what was reported, flagged as **unconfirmed/disputed, not verified fact**, until re-checked:
- Claimed-missing: a success-confirmation screen (zero file-wide name matches for "submitted"/"success"), a Cancelled-state screen (PRD has one, distinct from Rejected), CTA disabled/loading states for the Billing Merged form specifically.
- Claimed-stale: "Ask-Your-Admin" eligibility-blocked example still exists (4 copies file-wide) despite the 9/30 taxonomy fold-to-3-categories decision; the Eligibility Check (Error) frame's "Exploratory, not in PRD" label read as wrong against the PRD's own explicit Retry/Support-route requirement.
- Claimed duplication counts: Self-Correctable example ×3, Loading ×2, Rejected Detail ×2, Pending Detail ×2, Withdraw Request ×4, Withdrawn ×2, plus one orphaned loose card (`514:9614`) parented directly to the page root outside any section.
- **Don't treat any of the above as confirmed without re-verifying directly against the live file** — see [[feedback_figma_flow_audit_accuracy]].

## Session 2026-10-14: Badge/chevron alignment fix (root cause, not just polish), Eligibility-Blocked vs. form-validation clarified

**Ryan's Figma comment** ("Maybe we want the badge aligned with the text label? It is jumping around between pending and rejected and feels kinda floaty") turned out to have a real root cause, not just a nudge-it-over fix. The Settings Tab row renders `Label`, `Badge`, `Icon/Lucide/chevron-right` as flat siblings under `justify-content: space-between` — so Badge's position depended entirely on whether a trailing chevron sibling existed (Rejected had one, Pending didn't), which is exactly why it "jumped" between states. **Fix:** wrapped Label+Badge into their own auto-layout group (`Label + Badge`, 12px gap, center-aligned) so Badge always sits a fixed distance after the label regardless of what else is in the row; the chevron (when present) still gets pushed to the far edge by the row's own space-between. Applied to all 3 real instances of this row found in the file: Rejected sidebar tile (`514:11236`), Pending sidebar tile (`161:1362`), and the Rejected Detail screen's backdrop sidebar row (`521:4815`, inside `514:11452`).

**New Figma gotcha surfaced mid-fix, now generalized in [[feedback_figma_space_between_single_child]]:** grouping Pending's Label+Badge into one child (since Pending has no chevron) made the group jump to the horizontal center instead of staying left-aligned — Figma's `SPACE_BETWEEN` centers a lone child, unlike CSS `justify-content: space-between` which puts a single flex item at flex-start. Jackson caught this immediately ("pending frame looks wrong, they should be left aligned").

**Follow-up product/visual decision from Jackson:** Pending's row should also get a chevron (it had deliberately had none before — see the "dead end" note earlier in this file), and **both** chevrons (Rejected's and the new Pending one) should read as disabled. Fixed by cloning Rejected's real chevron instance onto Pending (incidentally also fixing the centering bug, since the row has 2 children again) and setting both chevrons to 45% opacity — matching the existing opacity-45 muted treatment already used on this row's Label icon+text (no dedicated "Disabled" variant exists on the icon component itself, confirmed earlier in this project).

**Eligibility-Blocked vs. form-validation, clarified:** Jackson asked whether `514:10947` ("Individual — Eligibility Blocked (Support-Required example)") is the right error state for "user fills out the form and it doesn't meet requirements." **No** — confirmed via screenshot that the sidebar still shows the neutral "Create an Organization" row (not a submitted request), meaning this is the **pre-submission eligibility-check** gate (one of the 3 taxonomy patterns), not a reaction to anything the user typed. What should actually handle "form doesn't meet requirements" splits into two real cases on the current Billing Merged card (`360:3175`):
1. **Client-side field validation** — structurally already supported (every `Input/SkyFi Input Field` instance carries an unused `State=Validation` variant + `Validation Error` text property), but the live example of this built earlier in the project **no longer exists in the file** — same recurring deletion/churn pattern hitting this file repeatedly. Also worth noting: Submit is already disabled-until-valid (opacity 0.4 on `386:6461`), so a true "submitted with an empty field" state may never be reachable via the UI at all — inline validation mostly matters for in-progress/post-blur feedback, not a submit-time block.
2. **Submit-time/server-side rejection** (org name/domain conflict, identity/authority not confirmed, compliance review) — maps to the PRD's own standardized Ops rejection-reason list, almost none of which are attributable to a single field. Recommended reusing the same blocking-card shell as `514:10947`, applied post-submission instead of pre-submission, with copy/icon swapped per the 3-category taxonomy.

**Open, not decided:** whether every PRD rejection reason gets the blocking-card treatment or whether any should surface inline on the still-open form instead — flagged as a question for Ryan/Asya, not resolved here. Jackson hasn't yet said whether to rebuild the missing inline-validation example.

## Meeting "Individual to Org" (2026-10-20, 7:45am MDT) — decisions that REVERSE prior built work, read via Granola
Attendees: Jackson, Vladimir Rusinov, Aspeya, Cody Fraser, Ryan, Viktor, Bogdan. This closes out several of the open threads above but **cuts scope below what's currently built in Figma** — don't treat the existing screens as still-current until the Figma pass below happens.

**MVP narrowed to free-tier individuals only** — Pro subscribers explicitly excluded (org admin's Pro subscription extending to the whole org makes billing math hard; very few users on Pro anyway, and orgs on Pro are on a complimentary track). Certificate of incorporation requirement dropped (ops no longer requires it).

**Three direct reversals of already-built/already-decided UX:**
1. **Withdraw flow: dropped, not just "exploratory."** Confirms/finalizes the 10/13 "Withdraw flow is now confirmed dead" finding (Asya: Vista can't discard a request) — today formally picks her "redirect to Support, no confirm-step" option over "remove the button entirely." Race-condition risk (user withdraws while Ops is mid-approval) was the stated reason to simplify. **Action: remove the Withdraw Request (Confirmation) and Withdrawn (Confirmation) screens** (`273:6760`, `273:6886`, plus the ×4/×2 duplicates the 10/13 audit found) rather than keep them as Ryan's-recommendation comps.
2. **Rejected state screen: dropped — "support handles all rejection paths."** This directly supersedes the **Rejected (Detail)** screen built 10/13 (`273:6257` / `514:11452`, with its prototyped click-through from the Rejected sidebar tile) — per Jackson's own action item below, this screen should be removed, not kept as "built." **Not yet clarified by the notes:** whether the **Rejected sidebar tile itself** (`514:11209`/`514:11236`, the status row+badge) also goes away, or whether it stays as a passive status indicator with no onward click-through (no destination screen, support handles the rest via an external notification). Confirm this distinction with Jackson/Ryan before deleting the tile — the notes only explicitly name the "screen," which reads as the Detail screen, not necessarily the sidebar row.
3. **Pending button: should be enabled, not disabled.** This **reverses the 2026-10-14 decision** (which added a chevron to Pending's row specifically to match Rejected, then set *both* chevrons to 45%-opacity disabled) — today's meeting wants Pending's row/button enabled so users can view status and reach support, not a dead/disabled-looking row. **Action: re-enable the Pending row's chevron/click-through** (opposite of the 10/14 fix) and decide whether it now needs a destination screen (the old `Individual — Pending (Detail)` screen, `278:3284`/`273:6635`, exists already and may now be exactly what this links to, instead of being dead-ended).

**Other decisions, net-new or clarifying (not reversals):**
- Entry point confirmed unchanged: "Create an Organization" row under My Profile's organization section (matches the 10/8 Product Weekly decision — Option B still canonical).
- Eligibility checks simplified: domain not Gmail/Yahoo, not on Pro, no duplicate org. **"Open orders block transition" requirement removed** — orders can transfer post-approval instead of gating submission on having none in-flight.
- Proposed new data-model concept: a third entity, **"org request"**, separate from User and Org — org request has its own lifecycle, the real Org record is only created on Ops approval, and orders get stamped with the org ID only after approval (not at request submission). Keeps individual access/billing fully intact if the request is later rejected. This is backend/data-model, not a new screen, but explains *why* Rejected can be this lightweight now (nothing was ever provisionally created to unwind).
- Data migration flagged (by Emil) as the biggest long-term risk; full migration dataset not yet defined. Aspeya to add migration tracking to the Clarity template going forward, as a standing acceptance-criterion for new features (not specific to this flow).

**Next steps / owners, verbatim from the meeting:**
- **Jackson:** update Figma to reflect today's decisions — remove the Withdraw flow, remove the Rejected state screen, enable the Pending button, incorporate other changes from today. *(Not yet started as of this read — this is the next action on this project.)*
- **Bogdan:** create the frontend Jira story for the individual-to-org flow (none exists yet).
- **Viktor:** share endpoint/API info for User Story 1 (SFEC-3596) — in progress, will send Bogdan details by tomorrow at the latest.
- **Someone (unassigned in notes):** get critical open items from this meeting into Jira, per Viktor's request.
- **Aspeya:** add data-migration tracking to the Clarity template.

**How to apply going forward:** before touching Figma, get the Rejected-tile-vs-Detail-screen ambiguity (point 2 above) nailed down with Jackson first — don't guess and delete the tile along with the detail screen if only the detail screen was meant. Otherwise this is a fairly mechanical cleanup pass against screens/node IDs already cataloged in this file and [[project_individual_to_org_transition]].

## Asya's written recap of the same meeting (same day, 2026-10-20) — resolves the Rejected-tile ambiguity above
Asya (PM) posted her own recap of this meeting, more precise on exactly the points flagged as unresolved above:

- **Resolves point 2 directly: the request entry/tile is KEPT, not removed.** "No separate Rejected screen. Keep the request entry and direct users to Support; individual access continues." So only the standalone **Rejected (Detail)** screen (`273:6257`/`514:11452`) gets removed — the sidebar tile/row (`514:11209`/`514:11236`) stays as a passive status indicator, just repointed to a Support handoff instead of its own detail screen. Don't delete the tile.
- **New concrete detail on Pending, not in the Granola summary:** "The Pending entry shows the submitted Organization name and is clickable, opening the status popup and Support route." So Pending's row is clickable → opens a status popup (the existing `Individual — Pending (Detail)` screen, `278:3284`/`273:6635`, is likely this popup, possibly needing a Support-route addition) rather than being a dead end. Consistent with the Granola summary's "Pending button should be enabled" but gives the actual destination.
- **Explicit instruction to Jackson**: "update the designs to reflect these decisions, **including removing the open-orders blocker and withdrawal flow**" — confirms the open-orders eligibility check removal (already in the Granola summary) as an explicit named part of Jackson's Figma update, not just an incidental architecture note.
- **Owners, slightly different framing than the Granola summary**: Asya (not Aspeya-to-Clarity-template as Granola framed it) will update the PRD/Jira, make sure Bogdan's frontend work is tracked, and add migration impact to **the PRD template** (possibly the same template Granola called "Clarity template," possibly a separate one — not reconciled). **Bogdan + Vladimir** (not just Viktor) are tasked to sync and cross-check the existing PRD migration inventory against the underlying records and flag omissions — inventory already explicitly includes Saved AOIs, watches, and recurring orders.

**Updated action item for Jackson, precise version**: remove the Withdraw flow and the Rejected *Detail* screen only (keep the Rejected/Pending sidebar tiles), remove the open-orders eligibility blocker, and make the Pending tile clickable into a status-popup-plus-Support-route screen.

## Opacity fix applied to both sidebar rows (2026-10-20, same day)
Audited the live Figma file directly (not just names) and found both the Pending row (`161:1362`) and the Rejected row (`514:11209`'s Settings Tab) still had their Label (`161:1363`/`514:11237`) and chevron (`532:5404`/`520:4814`) at 45% opacity — the 10/14 "match Rejected to Pending" disabled treatment, never reverted despite today's decision that Pending should read as enabled/clickable. Fixed both rows to full opacity (verified via screenshot: icon/org-name/chevron all render full-strength black on both rows now, badges stay PENDING-orange / REJECTED-red for the status distinction). Jackson explicitly asked to make Rejected match Pending's full-opacity treatment too, not just Pending alone — both rows are now visually "enabled," only the badge color differs.

**Still open, not done this pass**: neither row has a prototype click-through wired (reactions empty on both, confirmed via direct node read) — un-dimming is purely visual, the actual destination screens (status popup for Pending, Support hand-off for Rejected) still don't exist. See the open questions sent to Asya/team this same day for what those destinations should contain.
