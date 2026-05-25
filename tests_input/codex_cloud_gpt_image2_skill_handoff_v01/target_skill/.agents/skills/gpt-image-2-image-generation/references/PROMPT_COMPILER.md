# Prompt Compiler

This document defines the canonical schema for constructing prompts
targeted at gpt‑image‑2 and provides guidelines for assembling
effective, maintainable prompts.  A well‑structured prompt improves
instruction following, reduces drift and simplifies iteration.

## Canonical Prompt Schema

The prompt should follow this order:

1. **Scene/Context** – Describe the environment or setting.  For
   diagrams, specify the type of diagram and overall layout.  For
   photo‑like scenes, include time of day, lighting and atmosphere
   cues.

2. **Subject** – Identify the primary subject(s): people, objects,
   characters or concepts.  Include roles (e.g., scientist, product)
   and relative positions.

3. **Key Details** – List important attributes such as materials,
   textures, colors, styles, actions, interactions or diagram
   components.  For UI mockups, define sections and hierarchy.

4. **Exact Text to Render** – If the image must include text, quote
   it verbatim.  Specify typography (font style, weight, color,
   placement).  Spell out uncommon words or acronyms letter by letter
   to improve accuracy【707002318957576†L785-L789】.

5. **Reference Images and Roles** – Label each input image (e.g.,
   “Image 1: base photograph of a woman,” “Image 2: watercolor style
   reference”) and describe how they interact【707002318957576†L791-L795】.

6. **Must Preserve** – Enumerate elements that must remain unchanged:
   identity, facial features, body shape, pose, product geometry,
   layout, camera angle, lighting, brand elements, logos, colours,
   etc.【707002318957576†L1253-L1267】.  Reiterate these on each iteration
   to minimise drift.

7. **Must Change** – List specific modifications: new garments,
   inserted objects, removed items, translated text, environmental
   changes, style transfer.

8. **Negative Constraints** – Specify what must not appear: no
   watermarks, no extra text, no logos/trademarks, no added objects,
   no stylistic changes beyond those requested【707002318957576†L777-L783】.

9. **Output Format Notes** – Include guidance for the downstream
   caller (e.g., “size=1024x1536, quality=medium, format=jpeg,
   background=opaque”).

## Rules for Quoting Text

* Enclose exact text in quotation marks.  Example: `Billboard text:
  "Fresh and clean"`【707002318957576†L1383-L1388】.
* For unusual spellings, hyphenated words or brand names, spell out
  letter by letter (e.g., `H‑E‑L‑I‑X`) to improve character accuracy.
* If typography matters, include font style, weight, size, colour and
  placement.  Example: `Typography: bold sans‑serif, high
  contrast, centered, clean kerning`【707002318957576†L1383-L1388】.

## Separating Preserve/Change Instructions

* Place all preservation requirements in a distinct section
  (`Must Preserve`).  This reduces confusion about which elements are
  locked【707002318957576†L777-L783】.
* Place requested modifications in a `Must Change` section.  Avoid
  mixing them with preserved attributes.
* If the change is conditional (“only change clothing; do not change
  anything else”), state this explicitly and repeat the list of
  preserved attributes【707002318957576†L1253-L1267】.

## Referencing Multiple Input Images

* Assign each input image an index (Image 1, Image 2, etc.) and a
  short description.  Example: `Image 1: portrait of a man wearing a
  black t‑shirt; Image 2: Slayer T‑shirt design`.
* In the prompt, refer to the images by index and role: `Apply
  the design from Image 2 onto the shirt in Image 1`.
* When compositing, specify placement, scale and perspective: `Place
  the bird from Image 1 on the elephant in Image 2 so it sits on the
  elephant’s head`.

## Weak Prompt vs Compiled Prompt Example

**Weak prompt (user‑supplied):**

> “Make me a cool poster of a cat.”

**Problems:**

* The scene and style are unspecified.
* It is unclear whether the poster should include text or branding.
* No size, quality or audience is given.

**Compiled prompt:**

```
Scene/Context: A minimalist poster layout on a white background.
Subject: A photorealistic orange tabby cat sitting upright, facing the
viewer.
Key Details: Warm sunset lighting with soft shadows; modern minimal
design aesthetic.
Exact Text to Render: "Catitude" in bold sans‑serif, centered below
the cat.
Must Preserve: Poster layout and negative space.
Must Change: No additional changes; do not add other objects.
Negative Constraints: No watermarks, no extra text.
Output Format Notes: size=1024x1536, quality=medium, background=opaque,
format=png.
```

This structure makes the task explicit, improves adherence, and
supports better QA.