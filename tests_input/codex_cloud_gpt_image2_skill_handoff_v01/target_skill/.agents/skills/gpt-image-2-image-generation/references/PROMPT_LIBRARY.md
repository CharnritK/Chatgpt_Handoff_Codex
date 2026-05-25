# Prompt Library

This library provides reusable prompt templates for common
gpt‑image‑2 workflows.  Each template includes what the template is
best for, required inputs, a skeleton with placeholders, optional
refinements, a QA checklist and common failure modes.  Adapt these
templates to your needs; do not copy them verbatim when the user
provides specific details.

## 1. Infographics / Explainers

* **Best for:** Explaining structured information to a defined
  audience (students, executives, customers).  Works well for flow
  charts, diagrams, timelines and labeled posters【707002318957576†L1121-L1146】.

* **Required inputs:** Topic, audience, list of components or
  milestones, labels, arrows or connectors, lesson objective.

* **Skeleton:**

  ```
  Scene/Context: [type of infographic] on a clean background for
  [audience].
  Subject: [main concept] visualized as [diagram or flow].
  Key Details: Include [components], label them as [labels], use arrows
  to show [relationships], keep layout balanced with white space.
  Exact Text to Render: [title] and any labels or annotations.
  Must Preserve: Accuracy of terms and relationships.
  Must Change: [if updating an existing image, specify changes].
  Negative Constraints: No extra text, no decorative art.
  Output Format Notes: size=[1024x1536], quality=high.
  ```

* **Optional refinements:** Specify colour scheme, icon style (flat,
  line art) or callouts for key points.

* **QA checklist:** Check that all required components are present and
  correctly labeled; text is legible; diagram is balanced; no extra
  elements.

* **Common failure modes:** Missing components, illegible small text,
  overcrowded layout, inaccurate sequencing.

## 2. Scientific / Educational Visuals

* **Best for:** Biology, chemistry and physics diagrams, classroom
  explainers, scientific icon systems【707002318957576†L1121-L1146】.

* **Required inputs:** Lesson objective, audience, list of
  structures/steps/objects, required labels, desired style (flat,
  schematic, realistic).

* **Skeleton:**

  ```
  Scene/Context: [diagram type] designed for [audience]; white
  background.
  Subject: [scientific process or structure].
  Key Details: Show [steps/parts], label [list of labels], use arrows
  to indicate [flows]; consistent icon style.
  Exact Text to Render: Title “[title]”.
  Must Preserve: Scientific accuracy; clarity; no extra elements.
  Must Change: [any specific transformations].
  Negative Constraints: Avoid tiny text and decorative clutter.
  Output Format Notes: size=[1536x1024] or landscape, quality=high.
  ```

* **Optional refinements:** Colour coding for categories, callouts for
  key molecules or variables.

* **QA checklist:** Verify completeness of steps and labels; check
  readability; ensure visual consistency.

* **Common failure modes:** Misordered steps, missing labels,
  inconsistent icon sizes, overuse of decorative graphics.

## 3. UI Mockups

* **Best for:** Realistic mobile or desktop app mockups for product
  pitches, concept validation or user testing【707002318957576†L1091-L1104】.

* **Required inputs:** Screen type (mobile/desktop), primary
  sections (header, lists, cards, buttons), real content (product
  names, categories, specials), style preferences (minimalist,
  colourful).

* **Skeleton:**

  ```
  Scene/Context: [platform] app UI screen with [overall theme].
  Subject: Interface showing [header], [list or grid], [call‑to‑action].
  Key Details: White background, subtle accent colours, clean
  typography, minimal decoration; ensure hierarchy and spacing.
  Exact Text to Render: [screen title] and key labels.
  Must Preserve: Practical usability; real interface elements.
  Must Change: [if editing, specify updates].
  Negative Constraints: No concept‑art style, no clip art.
  Output Format Notes: size=[1024x1536] (portrait) or [1536x1024]
  (landscape), quality=medium or high.
  ```

* **Optional refinements:** Device frame inclusion, dark mode, a
  specific font family.

* **QA checklist:** Check that all sections are present; text is
  readable; spacing and alignment are consistent; looks like a real
  shipped product.

* **Common failure modes:** Over‑decorated designs, illegible text,
  unrealistic interactions, misaligned elements.

## 4. Slides, Diagrams, Charts and Productivity Images

* **Best for:** Pitch decks, workflow diagrams, charts, productivity
  pages and other professional artifacts【707002318957576†L1165-L1199】.

* **Required inputs:** Title, list of charts or diagrams, actual
  numbers or datasets, callouts or footnotes, brand style guidelines.

* **Skeleton:**

  ```
  Scene/Context: [type of slide or chart] with clean white
  background and modern typography.
  Subject: [chart type] showing [data]; [diagram] describing [process].
  Key Details: Use muted colour palette; include concentric circles,
  bar charts or flow diagrams as needed; footnotes in small text.
  Exact Text to Render: Title “[title]”; labels and data values.
  Must Preserve: Data accuracy and hierarchy.
  Must Change: [add or remove elements].
  Negative Constraints: Avoid clip art, gradients, decorative clutter.
  Output Format Notes: size=[1536x864] (landscape), quality=high.
  ```

* **Optional refinements:** Company logo placement, accent colour
  matching a brand guide.

* **QA checklist:** Verify data accuracy; ensure diagram clarity; check
  text hierarchy and legibility.

* **Common failure modes:** Inaccurate or fabricated numbers,
  cluttered slides, inconsistent visual language.

## 5. Product Extraction and Mockups

* **Best for:** Removing backgrounds from product photos, polishing
  product shots and preparing catalog or marketing assets【707002318957576†L1336-L1342】.

* **Required inputs:** Product image, whether realism or slight
  polishing is desired, contact shadow requirement.

* **Skeleton:**

  ```
  Scene/Context: Plain [background colour] background for product
  photography.
  Subject: [product description] extracted from input image.
  Key Details: Crisp silhouette, no halos or fringing; preserve
  geometry and label legibility; add subtle contact shadow only if
  specified.
  Exact Text to Render: None.
  Must Preserve: Product geometry, label text, colour.
  Must Change: Remove original background; apply light polishing if
  requested.
  Negative Constraints: Do not restyle the product; no extra objects
  or text.
  Output Format Notes: size=[1024x1536], quality=medium, background=opaque.
  ```

* **Optional refinements:** Specify polishing level (“light,” “none”),
  request multiple angles (requires multiple generations).

* **QA checklist:** Check for clean edges, preserved labels, correct
  lighting and shadow; ensure no background colour bleed.

* **Common failure modes:** Halo/fringing artefacts, blurred labels,
  unwanted restyling, transparent backgrounds (not supported in
  gpt‑image‑2【393341189291105†L2671-L2675】).

## 6. Marketing Creatives with In‑Image Text

* **Best for:** Ad concepts and mockups requiring realistic placement
  of short copy on products or scenes【707002318957576†L1375-L1379】.

* **Required inputs:** Product description, exact tagline or copy,
  composition hints (billboard, poster, social post), desired mood.

* **Skeleton:**

  ```
  Scene/Context: [scene description] (e.g., highway billboard at sunset).
  Subject: [product] featured prominently.
  Key Details: Photorealistic style; mood [e.g., warm and inviting];
  environment details like location and time of day.
  Exact Text to Render: "[exact tagline]" with typography [style,
  size, colour, placement].
  Must Preserve: Product appearance; clarity of copy; realism of
  environment.
  Must Change: [any modifications to product or background].
  Negative Constraints: No extra text, logos or watermarks.
  Output Format Notes: size=[1024x1536], quality=medium or high.
  ```

* **Optional refinements:** Camera angle, depth of field, inclusion of
  human models (requires additional constraints).

* **QA checklist:** Ensure text is exact and legible; product remains
  accurate; composition aligns with the brief.

* **Common failure modes:** Extra or duplicated text, misaligned text
  on curved surfaces, unrealistic environment.

## 7. Style Transfer

* **Best for:** Applying the visual style of one image to the content
  of another【707002318957576†L1221-L1224】.

* **Required inputs:** Base image, style image, description of new
  content if applicable.

* **Skeleton:**

  ```
  Scene/Context: Base scene as in Image 1.
  Subject: Same subject or [new subject] rendered in the style of
  Image 2.
  Key Details: Preserve palette, texture, brushwork from Image 2;
  maintain composition of Image 1; no extra elements.
  Exact Text to Render: [if any].
  Must Preserve: Scene layout, proportions.
  Must Change: Only the style; content if requested.
  Negative Constraints: No new objects, no text.
  Output Format Notes: size=[match base image], quality=medium.
  ```

* **Optional refinements:** Adjust saturation or contrast; specify
  whether to apply stylistic elements to all or parts of the base image.

* **QA checklist:** Confirm that style cues are correctly applied,
  content is preserved, no unwanted artefacts appear.

* **Common failure modes:** Overwriting content with style, failure to
  preserve composition, introduction of elements from the style image
  that were not requested.

## 8. Virtual Clothing Try‑On

* **Best for:** Ecommerce previews and fashion use cases where
  identity preservation is critical【707002318957576†L1251-L1267】.

* **Required inputs:** Base image of person, multiple clothing items,
  confirmation that likeness rights exist.

* **Skeleton:**

  ```
  Scene/Context: Same setting as Image 1.
  Subject: Person from Image 1 wearing garments from Images 2–N.
  Key Details: Fit clothing naturally to body; preserve pose,
  expression and hairstyle; match lighting and shadows; realistic
  fabric behaviour.
  Exact Text to Render: None.
  Must Preserve: Face, facial features, skin tone, body shape, pose,
  hair, expression, background.
  Must Change: Only the clothing.
  Negative Constraints: No accessories, no added text or logos.
  Output Format Notes: size=[1024x1536], quality=medium.
  ```

* **Optional refinements:** Colour matching garments, requesting
  multiple views or variations.

* **QA checklist:** Ensure clothes align with body and look naturally
  draped; identity preserved; lighting consistent.

* **Common failure modes:** Clothes floating or misaligned, identity
  drift, mismatched lighting or shadows.

## 9. Drawing → Image (Sketch Rendering)

* **Best for:** Converting line drawings or rough sketches into
  photorealistic or polished images【707002318957576†L1300-L1311】.

* **Required inputs:** Base sketch, desired materials and style,
  instructions about realism.

* **Skeleton:**

  ```
  Scene/Context: Photorealistic rendering of the scene in Image 1.
  Subject: Same layout and proportions as the sketch.
  Key Details: Preserve perspective; choose realistic materials and
  lighting consistent with the sketch; do not add new elements or
  text.
  Exact Text to Render: None.
  Must Preserve: Layout, proportions and perspective of the sketch.
  Must Change: Add realism and material detail; nothing else.
  Negative Constraints: No additional objects, no stylisation beyond
  realism.
  Output Format Notes: size=[match sketch aspect ratio], quality=medium.
  ```

* **Optional refinements:** Specify time of day or material palette.

* **QA checklist:** Check that the composition matches the sketch;
  realism is convincing; no extra elements.

* **Common failure modes:** Incorrect perspective, added objects,
  mismatched lighting.

## 10. Lighting and Weather Transformation

* **Best for:** Re‑staging a photo to depict different moods,
  weather conditions or times of day【707002318957576†L1412-L1418】.

* **Required inputs:** Base image, desired environmental change
  (season, weather, time of day), whether high input fidelity is
  needed.

* **Skeleton:**

  ```
  Scene/Context: Same setting as Image 1.
  Subject: Same subject(s) as Image 1.
  Key Details: Change [lighting/weather] to [desired state]; preserve
  composition, identity, geometry and camera angle; modify only
  environmental factors.
  Exact Text to Render: None.
  Must Preserve: Subject identity, geometry and layout【707002318957576†L1414-L1418】.
  Must Change: Lighting, shadows, atmosphere, precipitation, ground
  reflections.
  Negative Constraints: No new objects, no style changes beyond
  environmental effects.
  Output Format Notes: size=[match base image], quality=medium.
  ```

* **Optional refinements:** Specify season, time of day, intensity of
  weather.

* **QA checklist:** Confirm mood change is evident; subject and
  composition preserved; no extraneous alterations.

* **Common failure modes:** Unnatural lighting, inconsistent shadows,
  altered subject or background.

## 11. Character Consistency and Person‑in‑Scene Compositing

* **Best for:** Inserting a person or character into a new scene or
  maintaining consistent appearance across multiple images【707002318957576†L1474-L1494】.

* **Required inputs:** Base image of character, new scene description,
  instructions on pose and action.

* **Skeleton:**

  ```
  Scene/Context: [new scene description].
  Subject: Character from Image 1 in the new context; specify pose
  and action.
  Key Details: Preserve character’s face, body shape, hair and
  clothing; match lighting and perspective; describe background.
  Exact Text to Render: None.
  Must Preserve: Identity, pose, clothing, expression【707002318957576†L1474-L1494】.
  Must Change: Only the surroundings; include specified action.
  Negative Constraints: Avoid cinematic grading or stylised effects
  unless requested.
  Output Format Notes: size=[appropriate], quality=medium.
  ```

* **Optional refinements:** Specify mood (e.g., fear, joy); request
  multiple angles or variations.

* **QA checklist:** Confirm character’s appearance is consistent;
  scene looks realistic; no unwanted style drift.

* **Common failure modes:** Character’s face changes, inconsistent
  scaling, unnatural interaction with the environment.