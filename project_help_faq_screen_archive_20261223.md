---
name: project-help-faq-screen-archive-20261223
description: "Help/FAQ page built in Screen Archive from prod code; glass tokens, open gaps, questions for Ryan"
metadata:
  node_type: memory
  type: project
  originSessionId: b3c6e937-0f28-4409-8aca-a81ad78def10
  modified: 2026-12-23T17:55:51.472Z
---

Screen Archive file `JEIDeLGcOeibHPtYAP1vaQ`, page "🟡 Help / FAQ" (`961:11989`). Frames: 1.1 all collapsed `961:12110`, 1.2 row 2 expanded `961:12283`. Built from prod `/help` (skyfi-web `packages/ui/pages/static/HelpSection.tsx` + `content/FAQPosts.tsx`). 19 rows with prod's Lucide icons, help panel ("Didn't find your answer?"), "Powered by SkyFi v3.163.0" footer. Jackson dropped a map image ("SkyFi Map") as page background; I added a "White Wash" rect above it. Content is centered in the area right of the 64px side nav.

Glass in prod: closed rows have no fill, 1px `border.transparentSubtle` (blackAlpha.200), blur 20, inner 1px white 90% highlight. Open/hover adds `bg.glass` (whiteAlpha.800) and `border.transparentMuted`. Constellation already has `background/bg glass (custom)`, `bg glass subtle (custom)`, `border transparent subtle/muted (custom)`; those are bound. Blur and inner highlight are plain effects (no effect style exists).

**Why:** Jackson said build exactly like prod, then post questions about changes.
**How to apply:** Open gaps: plus/minus indicator (Accordion Button only has chevron, leading icon is hidden in main so I wrapped it), links footers only on row 2, SKYFI wordmark missing, panel radial gradient missing, Rowan docked panel missing, blur not visible in exports. Proposed to Ryan (not done, ask before Constellation edits): Glass effect style, FAQ item component with body+links, accordion leading icon + plus/minus, radius token (rows use raw 6), menu 1px gray.600 border, avatar 48px size. Related: [[project-profile-settings-screen-archive-20261222]]
