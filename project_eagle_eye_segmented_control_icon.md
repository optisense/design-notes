---
name: project-eagle-eye-segmented-control-icon
description: "Replacing a production segmented control's confusing custom icon/affordance with the 'eagle eye' option Ryan already approved; black variant + mockup-for-handoff still to build"
metadata: 
  node_type: memory
  type: project
  originSessionId: a5249761-853d-4721-bff3-8c8f407db832
  modified: 2026-10-23T14:01:57.710Z
---

On the 2026-10-22 2pm call, Ryan reviewed Jackson's comments on a specific segmented control currently live in production — a fully custom one-off component (not from Constellation), with white and black treatments that "aren't clearly delineated" and a small "OR" glyph in the middle that doesn't read as interactive ("wasn't clear they were buttons, so they slapped an OR on it").

**Decided**: replace it with the "eagle eye" icon option Jackson proposed — Ryan: "I'm cool with that one." Also agreed to build a black variant of it (Ryan has no appetite to fully retire the black option, just make it a proper variant of the new design) so both light and dark can be mocked up and shown to Daniel or Angel, who have capacity to actually swap it into the real product.

**Not yet done**: building the black variant, mocking both into real screens, and handing off to Daniel/Angel. Ryan separately noted that once the real component is swapped, he'll need to revert a local override he made in his Projects file back to the shared component.

**How to apply**: this is a distinct item from [[project_segmented_control_stroke_debate]] (that one is about Track stroke/radius math on the Constellation Forms/Segmented Control). This one is about icon/legibility on a different, currently non-Constellation, custom segmented control.
