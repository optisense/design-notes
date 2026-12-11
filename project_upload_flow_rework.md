---
name: project-upload-flow-rework
description: "Workstream surfaced 2026-10-27 (Ryan 1:1): the upstream AOI upload flow needs a rework before Collection Orchestration multi-AOI ships. Real bugs: Z-index/scrim issues by access point, silent forced-save to My Areas, poor error handling over 500 points. 2026-10-27: 5-screen Figma concept built — Upload → Review AOIs (default) → Review AOIs with bulk action bar (Add to Project/Task Now/Delete per selection) → destination step for the remainder → Add to Project expanded. All real Constellation components, audited twice. 2026-10-28 Design Sync review: Task+AddToProject conflict resolved (project step stays inside the modal); Archive uses the same uploader with undefined multi-polygon behavior, flagged unresolved; 'too many upload buttons' meta-question raised, not scoped."
metadata:
  node_type: memory
  type: project
  originSessionId: 4cec16cf-8db8-4684-aec0-39e0002e3806
  modified: 2026-10-28T20:39:36.573Z
---

Surfaced in [[project_collection_orchestration]]'s 2026-10-27 10:15am 1:1 with Ryan, under "Upload Flow Rework." Ryan and a colleague (Mikkel) both independently want the *upstream* AOI upload flow reworked **before** multi-AOI ships — not a nice-to-have, a blocking prerequisite in their view.

## Real bugs/gaps named
- **Z-indexing/scrim bugs that vary by access point** — the upload modal/overlay doesn't render consistently depending on where in the app the user triggers it from.
- **Uploads currently force everything into My Areas, with no indication to the user that this happened.** This is the direct answer to the question Jackson raised earlier the same day about whether upload always defaults to saving in My Areas — it does, silently, and the silence itself is the flagged bug, not just the default behavior.
- **Poor error handling**: a file over 500 points gets a generic blocking error with no actionable detail — no guidance on what to fix or how.

## What the reworked flow should support
Not a single forced path — the user should be able to:
- Save to My AOIs
- Task immediately
- Save to a Project
- Some combination of the above

**Concrete idea floated**: add an explicit "Add to Project" option right at the upload step, for anyone who doesn't want My-Areas-only behavior — rather than making Project-saving something that only happens later, downstream.

## Relationship to Collection Orchestration
This is upstream of, and a prerequisite for, CO's multi-AOI work — not part of CO Phase 2 itself. Yordan's strong view (same meeting, see [[project_collection_orchestration]]) that multi-AOI users always arrive with a shapefile makes this upload flow the real front door for that whole feature, which is why Ryan/Mikkel want it fixed first rather than building multi-AOI on top of known-broken upload behavior.

## Status
Not yet scoped as a design deliverable — surfaced as a need in this meeting, no owner or timeline assigned yet. Worth checking who picks this up (design: Jackson vs. Dominic vs. someone else) and whether it gets its own epic or rides inside an existing one.

## How to apply
Before designing any new upload-entry-point work for Collection Orchestration (file upload, My Areas upload), check whether this rework has started — building new multi-AOI upload UX on top of the known Z-index/silent-My-Areas/poor-error-handling bugs would just compound them. Flag this dependency explicitly if asked to scope upload-related Collection Orchestration work.

## First concrete build, 2026-10-27 (same day)
Built the actual 2-step modal concept in Figma, on the Collection Orchestration file (`VoE2GKSPRffYrw8ZUsF24i`), page "🚧 Phase 2: Multiple AOI" (`1279:28677`), new section **"🚧 Upload Flow Rework: New Upload Modal (10/27)"** (`1974:10428`). Decision locked in first (Jackson chose over 2 alternatives): the new My Areas / Task Now / Add to Project destination choice lives as a **second step after file selection**, not inline in the upload modal itself — matching the existing "Add to Project" footer-dropdown pattern already built elsewhere in this file, not a literal reading of "at the upload step."

**3 screens built, all from real/current design-system components** (not redrawn from the old flattened screenshot reference at `722:32851` in the Examples/Reference page — that capture was used only as a visual reference, per [[feedback_ground_in_real_evidence]]):
- **Screen 1 — Upload AOI File** (`1974:10476`): unchanged step, rebuilt using the real `Overlays/Dialog` component (detached for body editing) and the real `Forms/File Upload` component (Layout=Stacked variant, last updated 2026-10-22 — simplifies the old design by using the component's own built-in "Select File" button instead of a redundant external button below a static box).
- **Screen 2 — Where should this go? (NEW)** (`1977:10453`): shows the parsed file (`tribeca-site.geojson`, "1 Area of Interest detected · 25 km²") and 3 real `Forms/Checkbox Card` instances — **Save to My Areas** (checked by default, matching today's actual silent behavior but now explicit), **Task Immediately**, **Add to Project** — all independently selectable (checkboxes, not radio), matching the meeting note's "or combination." Footer: Cancel + Continue.
- **Screen 2b — Add to Project expanded (NEW)** (`1978:10419`): same screen with Add to Project checked, revealing an inline panel that reuses the **real** search-to-add-to-project input and "Create a New Project" button cloned directly from the existing Add-to-Project modal (`1944:12771`, `1944:12772`) — not rebuilt, for guaranteed visual consistency.

**Real gotcha hit and fixed, worth remembering**: a component's auto-width text node (`textAutoResize: WIDTH_AND_HEIGHT`) clipped against its own instance's visual bounds when given new, longer text — the box itself reported a width that fit on paper, but rendering still clipped. Fix was to detach the nested instance (not just the top-level one) and switch that text node to `textAutoResize: 'HEIGHT'` with an explicit fixed width so it wraps instead of relying on single-line auto-width. Same family as the already-documented instance-nesting append restriction — any nested instance, not just the top-level one, needs detaching before its children's text sizing can be trusted after a content change.

**Not yet done**: these are static concept screens, not interactive states — no validation/error states (e.g. the >500-point file error mentioned in the original bug report) and no wiring of what "Continue" actually does per combination of checked boxes. Next real step is bringing this to Ryan/Mikkel for reaction before going further.

## Polish pass, same day: real backdrop + real close button + Constellation audit
Jackson asked for 2 fixes plus a standards check:
- **Real backdrop**: each of the 3 screens now sits over a cloned copy of the real "AOI Mode" screen (Tribeca Project, Areas of Interest tab, node `1954:17951`) with a 55%-opacity black scrim, instead of a flat gray fill — makes the concept read as an actual in-app modal rather than a floating card.
- **Real close button**: swapped the Dialog component's bare close icon for a real `Buttons/Close Button` instance (Size=sm, Dark background=False) in all 3 dialogs.
- **Constellation audit, clean**: every component instance across all 3 dialogs — `Overlays/Dialog`, `Forms/File Upload`, `Forms/Checkbox Card`, `Forms/Checkbox Control`, `Buttons/Button`, `Buttons/Close Button`, `Map/Search Bar`, every `Icon/Lucide/*` — resolves to **❖ Constellation Library**, none deprecated/legacy. Verified by walking every instance's main component library, not just assumed.

**Real gotcha hit and fixed, worth remembering**: after detaching the top-level `Overlays/Dialog` instance, it's still a **VERTICAL auto-layout frame** underneath (the component is built with auto-layout, not absolute positioning) — appending the new close-button instance and setting `.x`/`.y` directly silently did nothing (it got flow-positioned into the auto-layout instead, landing near the bottom of the modal). Fix: set `layoutPositioning = 'ABSOLUTE'` on the new child *before* setting its x/y — same family as the already-documented "auto-layout silently overrides manual position" gotcha, but a reminder that **detaching an instance does not make it a plain absolute-position frame** if the source component itself used auto-layout.

## Real-component correction, same day: detaching breaks "real Constellation component" status
Jackson caught that the File Upload dropzone in Screen 1 was no longer a real component — it had been detached earlier in this same session to fix a text-clipping bug, which silently downgraded it from a live Constellation instance to a static frame. **Lesson: detaching an instance to fix a sizing/position problem quietly fails the "use real components" requirement, even when it still looks correct.** Fix applied: rebuilt the dropzone as a genuinely live `Forms/File Upload` instance, and fixed the clipping a different way — kept the replacement constraint text *short* (component is designed for short strings like "JPG, JPEG, PNG up to 5MB", not a full sentence) so the instance's own auto-width text box never needs repositioning or resizing, which avoids the restriction entirely. **General rule going forward**: prefer shortening/adjusting content to fit a live instance's real constraints over detaching to force a fit — detaching should be a last resort for this file's "real Constellation components only" bar, not a routine fix.

## Added a batch-review step, same day (Jackson's idea, mid-build)
Jackson flagged a real gap while reviewing the 3-screen flow: nothing let a user handle AOIs differently from each other — add some to a Project but not others, task one immediately, delete some — before committing to a single destination for the whole batch. Directly reflects the PRD's own Phase 2 language ("review the batch at a glance... confirm the whole set or adjust individually") and ties together Yordan's "users always arrive with a shapefile" point from the Ryan 1:1 with Ryan's own "AOI collections" grouping idea — this is the first concrete screen built against that batch-review requirement.

**Two new screens inserted between Screen 1 and the old Screen 2** (now 5 screens total, Screen 2/2b shifted right to make room):
- **Screen 1.5a — Review Areas of Interest** (default state): shows "3 areas detected in tribeca-collection.geojson", a real `Forms/Checkbox Control` + colored thumbnail + name/size + a `Layer Button` (icon swapped to `trash-2`) per row, for Tribeca/Battery Park City/SoHo — all unchecked, footer is Cancel + Continue.
- **Screen 1.5b — same screen, 2 of 3 checked** (Tribeca + SoHo): checked rows get a subtle gray highlight, and the normal footer is replaced by a real **bulk action bar** — "N selected" + **Add to Project** + **Task Now** + an "OR" divider + a genuinely destructive-styled **Delete** button (Outline variant, stroke/label bound to the real `border/border error` and `text/fg error` Constellation semantic color variables — not a hardcoded red hex).
- **Screen 2 (old "Where should this go?") is now reframed** as the step for whatever's left over after individual bulk actions — caption updated to "Where should the rest go?" — rather than always being a strict per-single-AOI step.

**Real gotchas hit and fixed**:
- `layoutSizingHorizontal = 'FILL'` thrown when set on a freshly-created auto-layout row *before* appending it to its parent list — same Rule 12 ordering issue as always (append first, then set FILL), worth re-flagging since it's easy to reintroduce when building rows in a loop.
- The exact componentSetKey read off an existing `Layer Button` instance's `mainComponent.parent.key` (`32834317141f0f3db09202d73a00880f05cd55f3`) **could not be imported** via `importComponentSetByKeyAsync` (errored "not found") despite the instance itself reporting `remote: true` — worked around by cloning the existing live instance directly (`figma.getNodeByIdAsync` + `.clone()`) instead of re-importing by key. Lesson: a component's own reported key isn't always a safe/stable input to `importComponentSetByKeyAsync` in this environment — prefer cloning an already-placed real instance when one exists in the file, over re-deriving and re-importing its key.
- Confirmed `Layer Button` is genuinely Constellation despite `search_design_system` not surfacing it well by name — cross-checked via `get_libraries`, which shows only one library (❖ Constellation Library) is actually subscribed to this file, so any `remote: true` instance in it has to come from there regardless of search ranking.

**Full Constellation audit re-run after this addition**: every instance across all 5 screens — `Forms/File Upload`, `Buttons/Button`, `Buttons/Close Button`, `Forms/Checkbox Control`, `Forms/Checkbox Card`, `Layer Button`, `Map/Search Bar`, every `Icon/Lucide/*` — still resolves cleanly to ❖ Constellation Library, nothing detached or legacy.

## Deadline reconfirmed, 2026-10-27 1:20pm (Dominic 1:1)
In a separate meeting the same day ("Provider-specific options and tasking revamp strategy with Dominic"), Jackson's action item was reconfirmed: post the multi-AOI designs (this upload flow, including the review/bulk-select step) in product-internal for review before tomorrow's (2026-10-28) Collection Orchestration meeting. Same deadline already tracked in [[project_collection_orchestration]] from the Ryan 1:1 earlier that day — now confirmed from a second, independent conversation.

## Product-internal write-up drafted, 2026-10-28 (meeting day)
Short Slack-style message drafted to fulfill the above action item: what the new review/bulk-select step does (add some AOIs to a project, task one immediately, delete others, without forcing one destination on the whole batch), the specific bug it fixes (uploads silently saving to My Areas with no indication, flagged by Ryan/Mikkel), confirmation everything is real Constellation components built over the actual live screens, and the Figma link (fileKey `VoE2GKSPRffYrw8ZUsF24i`, section node `1974:10428`, "🚧 Upload Flow Rework: New Upload Modal"). Kept intentionally short per the Slack-short/PRD-long split confirmed the same day in [[feedback_jackson_voice_writing]] — this one didn't need a separate long version since the design work itself (not a strategic scope/priority question) was the whole point.

## Reviewed in the 1pm Design Sync, same day (Ryan, Dominic) — read via Granola transcript
One real logic gap caught and resolved, one new gap surfaced and left open:

**RESOLVED — Task Immediately + Add to Project conflict.** Dominic caught that checking both "Task Immediately" and "Add to Project" with no project chosen yet is ambiguous — which happens first? Jackson's resolution: the create/choose-project step happens **inside the same modal**, not as a separate exit; once that step completes, the user lands directly in the tasking screen with the AOIs already pre-populated. No redesign needed, just this sequencing clarified.

**NEW, UNRESOLVED — the same uploader is also used in Archive.** Ryan flagged that Archive has this identical upload component, and multi-polygon upload behavior there is literally undefined today — nobody in the room knew what currently happens (shows one match? none? silent failure?). Dominic's framing: **Archive mosaicing is conceptually Archive's own version of collection orchestration** — single AOI, filled by matching existing images, with tasking only used to fill coverage gaps — a genuinely different flow from multi-AOI tasking, not the same problem wearing a different skin. For now: an unsupported multi-polygon upload in Archive should **warn or redirect**, not silently attempt something undefined. Not yet designed.

**NEW, bigger meta-question raised but explicitly not answered**: Dominic asked "do we have too many upload buttons?" — map toolbar, Tasking sidebar, My Areas, and Archive each have their own independent upload entry point today. Flagged as something this broader AOI-flow cleanup initiative will probably need to address eventually, but not scoped or owned as of this meeting — don't assume it's been decided either way if it comes up again.

**How to apply**: before extending this upload-flow concept further, check whether the Archive multi-polygon warning/redirect state has been designed yet — it's a real gap in the current 5-screen concept, not just a hypothetical edge case, since the exact same uploader ships in both places today.
