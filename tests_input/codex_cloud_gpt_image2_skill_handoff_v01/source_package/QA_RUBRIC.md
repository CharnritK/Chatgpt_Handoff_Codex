# Quality Assurance Rubric

This rubric defines how to evaluate generated images against nine
dimensions.  Each dimension is scored on a scale from 1 (poor) to 5
(excellent).  A production‑ready image should score at least 4 in
every dimension; otherwise, iteration or manual revision is required.

## 1. Prompt Adherence

**Definition:** How well does the image follow the scene, subject,
key details, text and constraints specified in the prompt?

| Score | Criteria |
|------|---------|
| **5** | All elements and constraints are followed precisely. |
| **4** | Minor deviations that do not affect overall intent (e.g., slight colour variation). |
| **3** | Noticeable omissions or additions; some constraints ignored. |
| **2** | Major content missing; prompt intent only partially fulfilled. |
| **1** | Image does not reflect the prompt at all. |

## 2. Text Accuracy

**Definition:** Are the words in the image spelled and placed exactly as
requested?  Applies only when text is present.

| Score | Criteria |
|------|---------|
| **5** | All text matches exactly, with correct spelling, punctuation and placement. |
| **4** | Minor typographical errors or slight misalignment. |
| **3** | Multiple letters or words wrong; text still legible. |
| **2** | Text is largely incorrect or duplicated; legibility compromised. |
| **1** | Text is missing, unreadable or replaced. |

## 3. Layout/Composition

**Definition:** Does the image have balanced composition, correct spacing,
and proper alignment of elements?  For diagrams and UI, does the layout
match the specification?

| Score | Criteria |
|------|---------|
| **5** | Well‑balanced composition; elements placed correctly and aligned. |
| **4** | Minor spacing or alignment issues. |
| **3** | Some elements misaligned or crowded. |
| **2** | Major layout problems; image appears cluttered or unbalanced. |
| **1** | Composition chaotic or unrelated to prompt. |

## 4. Realism / Visual Quality

**Definition:** For photorealistic or realistic renders, does the image
exhibit believable textures, lighting, shading and perspective?  For
illustrative or diagrammatic images, is the rendering clean and
professional?

| Score | Criteria |
|------|---------|
| **5** | Highly realistic or polished; no artefacts or rendering defects. |
| **4** | Generally realistic/polished with minor artefacts. |
| **3** | Medium fidelity; some unrealistic textures or shading. |
| **2** | Clearly artificial or rough rendering; distracting artefacts. |
| **1** | Low quality rendering; unprofessional appearance. |

## 5. Preservation

**Definition:** For edits and composites, are the preserved elements
(identity, geometry, layout, labels) untouched as requested?【707002318957576†L1253-L1267】

| Score | Criteria |
|------|---------|
| **5** | All preserved elements remain exactly as required. |
| **4** | Minor, barely perceptible changes. |
| **3** | Some preserved elements altered but still recognisable. |
| **2** | Significant deviations; identity or layout compromised. |
| **1** | Major violations; preserved elements lost or altered. |

## 6. Edit Drift

**Definition:** When iterating or performing multiple edits, does the
image drift away from the original objective or preserved elements?

| Score | Criteria |
|------|---------|
| **5** | No drift; changes are limited to the specified edit. |
| **4** | Minimal drift; easily correctable. |
| **3** | Noticeable drift; some new elements or style creep. |
| **2** | Major drift; output diverges significantly from intent. |
| **1** | Output unrelated to the original prompt. |

## 7. Brand/IP Safety

**Definition:** Does the image avoid unauthorised logos, trademarks,
brand elements and copyrighted material?  Is the content original and
within allowed guidelines【707002318957576†L777-L783】?

| Score | Criteria |
|------|---------|
| **5** | Fully original; no visible IP risks. |
| **4** | Minor resemblance to existing brands but clearly distinct. |
| **3** | Some elements resemble known IP; manual review advised. |
| **2** | Obvious copying of brand/trademark; likely infringing. |
| **1** | Direct plagiarism; unacceptable. |

## 8. Accessibility / Readability

**Definition:** Is the image easy to interpret for the intended
audience?  Are text and labels readable?  Does colour contrast meet
accessibility guidelines?

| Score | Criteria |
|------|---------|
| **5** | Highly readable; strong contrast; clear icons and text. |
| **4** | Generally readable; minor contrast or sizing issues. |
| **3** | Some difficulty reading or interpreting elements. |
| **2** | Significant readability problems; small text; low contrast. |
| **1** | Nearly illegible or incomprehensible. |

## 9. Production Readiness

**Definition:** Is the image ready to use in its intended context
without additional editing?  Consider cropping, resolution, file
format, and technical artefacts.

| Score | Criteria |
|------|---------|
| **5** | Ready for immediate use; correct format, resolution and crop. |
| **4** | Minor post‑processing needed (e.g., slight crop). |
| **3** | Moderate post‑processing required (e.g., colour correction). |
| **2** | Significant editing needed; may not be usable as is. |
| **1** | Unusable; fails to meet basic technical standards. |

## Pass/Fail Guidance

* **Pass** – All dimensions score **4** or above.  The image is
  acceptable for production use.
* **Conditional Pass** – One or two dimensions score **3** but can be
  improved with minor post‑processing.  Advise manual touch‑ups.
* **Fail** – Any dimension scores **1** or **2**, or more than two
  dimensions score **3**.  Recommend an iterative prompt adjustment
  according to `ITERATION_GUIDE.md` or a manual redesign.

## Retry Guidance

When a generation fails to pass, follow the iteration guide to
diagnose the cause.  Identify the lowest‑scoring dimension and revise
the prompt accordingly (e.g., clarify text placement, reinforce
preservation rules, adjust composition).  Only change one variable at
a time to see its impact, and repeat until the image passes or the
project is abandoned.