# Reference Image Policy

This document outlines how to interpret and handle reference images in
gpt‑image‑2 workflows.  Correct handling of input images is essential
for preserving identity, geometry and style, and for avoiding cost
surprises.

## Image Roles

When a user supplies images, ask them to label each one with a role.
Roles determine how the prompt compiler references the image and what
must be preserved.

* **Base Image** – The primary image that will be edited or
  transformed.  Preserve everything outside of the masked region
  (if a mask is provided), including identity, geometry, layout and
  lighting【707002318957576†L1253-L1267】.
* **Subject Reference** – An image containing a person, object or
  character whose appearance should be reproduced or preserved in the
  output.  Clearly specify which attributes to lock (face, body
  shape, pose, expression, clothing)【707002318957576†L1253-L1267】.
* **Style Reference** – An image whose palette, texture, brushwork or
  aesthetic should be applied to the base image.  Preserve style
  cues; avoid introducing new content【707002318957576†L1221-L1224】.
* **Product Reference** – A product image to be extracted, cleaned or
  combined into another context.  Preserve geometry and labels; remove
  backgrounds and add subtle polishing only【707002318957576†L1336-L1342】.
* **Layout Reference** – A diagram, UI or poster used to indicate
  layout and hierarchy.  Preserve structure while updating text or
  visual style.
* **Mask** – A binary or alpha image that defines the region to edit.
  Pixels outside the mask are preserved.  For complex masks, ensure
  edges are well defined.

## Preservation Rules

1. **Identity Preservation** – When editing photos of people, lock
   the person’s face, hair, skin tone, body shape and pose【707002318957576†L1253-L1267】.
2. **Geometry and Layout** – When editing diagrams or UI, preserve
   the layout, spacing and relative proportions.  Only change
   specified elements.
3. **Brand Elements** – Keep logos, colours and brand shapes intact
   unless explicitly directed otherwise.  Never introduce third‑party
   logos or trademarks.【707002318957576†L777-L783】
4. **Lighting and Camera Angle** – Unless the task is to adjust
   lighting, preserve the original angle and lighting conditions.
   For composites, match lighting and shadows across images.
5. **Label Integrity** – For products and diagrams, preserve
   in‑image text exactly as it appears; do not restyle or distort
   labels【707002318957576†L1336-L1342】.

## Multi‑Image Compositing

When combining multiple images:

* **Scale and Perspective** – Align subjects so that their scale and
  perspective match.  Resize secondary images to match the base
  image’s scale before compositing.
* **Lighting and Colour** – Match lighting direction, intensity and
  colour temperature across images.  If necessary, ask the user which
  lighting to adopt.
* **Shadows and Occlusion** – Add realistic shadows and handle
  occlusion naturally (e.g., a person’s feet should cast a shadow on
  the ground and be partly behind objects if appropriate).
* **Order of Operations** – Identify which image is the base and
  which elements are being added or replaced.  Apply style transfer
  separately from compositing to avoid mixing instructions.

## Identity, Likeness and Brand Risks

* **Consent and Rights** – Confirm that the user has the right to
  edit images of people.  For likeness‑sensitive edits, flag for
  manual review.
* **Copyright and IP** – Do not copy or recreate proprietary logos,
  trademarks or copyrighted art.  When a user requests a
  brand‑related image, advise them to supply their own brand assets or
  consult a designer.  Use placeholder text or symbols instead of
  infringing elements.
* **High‑Fidelity Inputs** – gpt‑image‑2 always processes input
  images at high fidelity【393341189291105†L2652-L2655】, meaning that
  large reference images increase cost.  Recommend resizing reference
  images to the smallest useful size before sending them to the API
  to reduce token usage【333239311742689†L70-L81】.

## Handling Masks and Edit Regions

* If the user provides a mask, ask them to confirm that the mask
  accurately covers the area to edit.  Misaligned masks cause
  unintended alterations.
* For complex edits, recommend creating a mask externally and
  uploading it.  The skill cannot draw masks.

## Unknown or Ambiguous Roles

If an image’s role is unclear, ask the user to describe its purpose.
Do not assume the role.  Misinterpreting a reference image can lead to
incorrect prompts and poor outputs.