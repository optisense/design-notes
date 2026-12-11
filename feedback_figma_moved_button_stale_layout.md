---
name: figma-moved-button-stale-layout
description: "Moving a button instance from a full-width wrapper into a hug row left it rendering as a black block with no label on Jackson's client; fix was a fresh instance"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 2853a05d-41bf-4266-bff1-f1d99e5eb885
  modified: 2026-12-07T16:20:37.851Z
---

On 2026-12-07, in the CO file Option 6 footer (`3465:15182`), I moved the Add to Cart `Buttons/Button` instance out of a full-width "Footer Actions" frame into a horizontal Content row and set it to HUG. The API read back correct child positions (icon x=16, label x=40) and the API screenshot looked right. Jackson's Figma still showed a black block with no label and a phantom cart icon off the right edge, at the old full-width icon position. Cycling sizing FIXED then HUG did not fix it. Replacing it with a fresh instance of the same main component (`createInstance`, copy `componentProperties`, `insertChild` at the same index, remove the old one) did.

**Why:** the instance kept stale child layout on the client side after the resize, even though the file data was correct. API screenshots and API reads cannot detect this.

**How to apply:** when moving a button instance between containers of very different width, don't rely on resizing it. Recreate it fresh from its main component. If Jackson reports missing text or a black block while API reads look fine, recreate the instance first before debugging fills or variables. Related: [[feedback_figma_clone_fill_axis_collapse]], [[feedback_figma_nested_instance_resize]].
