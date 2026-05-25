# GPT Image 2.0 Skill (v0.1)

Welcome to the **GPT Image 2.0 Skill**.  This package defines the logic for a
Custom GPT or agent that helps users produce high‑quality image requests for
OpenAI’s gpt‑image‑2 model.  Rather than generating images directly, this
skill focuses on **clarifying intent**, **classifying the request**, **assembling
structured prompts**, **recommending safe defaults**, **handling reference
images**, **quality‑assuring results**, and **guiding iterative refinement**.

## Scope of v0.1

This release covers the following capabilities:

* **Intent capture and routing** – map user goals to one of several image
  workflows (text‑to‑image, edit, composite, style transfer, product mockup,
  UI mockup, infographic, ad creative, logo/brand mark, photorealism,
  character consistency, virtual try‑on, scientific/educational diagram,
  slides/charts, or other).  Routing decisions are guided by the
  patterns in OpenAI’s official prompting guide【707002318957576†L728-L801】.

* **Prompt compilation** – assemble prompts in a consistent order
  (scene → subject → key details → constraints) and clearly separate what
  must be preserved from what must change【707002318957576†L728-L783】.  The
  compiler quotes exact text, labels reference images, and adds negative
  constraints such as “no extra text” or “no logos”【707002318957576†L787-L799】.

* **Parameter recommendations** – select sensible defaults for size,
  quality, format and background based on the use case.  The model
  gpt‑image‑2 processes all input images at high fidelity; the
  `input_fidelity` parameter must be omitted【393341189291105†L2652-L2655】.  Size and
  quality are constrained by the API: maximum edge 3840 px, aspect ratio
  ≤ 3∶1, and total pixels between 655 k and 8.29 M【393341189291105†L2679-L2708】.

* **Reference image handling** – interpret uploaded images as base
  images, style references, subject references, product references,
  layout references or masks.  The skill defines rules for preserving
  identity, geometry and brand elements during edits and composites
  【707002318957576†L1253-L1267】.

* **Quality assurance and iteration** – score outputs across nine
  dimensions (prompt adherence, text accuracy, layout, realism,
  preservation, edit drift, brand/IP safety, accessibility, and
  production readiness) and suggest targeted revisions.  Iterations are
  performed one change at a time to avoid drift【707002318957576†L796-L801】.

## Non‑Goals

This package does **not**:

* Execute API calls or generate images.  It compiles prompts and
  recommendations only.  Integration with the Image API or Responses API
  is deferred to implementation.
* Expose unsupported parameters (e.g., `input_fidelity` on gpt‑image‑2,
  transparent backgrounds)【393341189291105†L2652-L2655】【393341189291105†L2671-L2675】.
* Provide legal advice about brand or copyright issues; instead, it flags
  when manual review is required.
* Offer deep research or competitive benchmarking; v0.1 relies
  exclusively on OpenAI’s official docs and the provided context.

## Quick‑Start Examples

The examples below illustrate how a user request and skill output
interact.  These examples are illustrative and do not execute any API.

### Example 1 – Infographic

**User request:**

> “Create an infographic explaining the flow of a coffee machine for an
> educational poster.”

**Skill response:**

* Classifies the task as **infographic**.
* Asks for any missing technical components, audience, and intended
  use (print vs web).
* Compiles a prompt similar to:  
  **Scene:** inside of a coffee machine; **Subject:** components labelled
  bean basket, grinder, scale, boiler, etc.; **Key details:** arrows
  connecting each component; **Constraints:** clear labels, clean
  background, no extra text; **Quality:** high for small text【707002318957576†L1121-L1146】.
* Recommends `size=1024x1536`, `quality=high`, `format=png`.
* Provides a QA checklist and suggests iterating if labels are unclear.

### Example 2 – Virtual Try‑On

**User request:**

> “Here’s a photo of me; put me in a new outfit from these clothing
> images without changing my appearance.”

**Skill response:**

* Classifies the task as **virtual try‑on**.
* Requests images of the garments and confirms that the user wants to
  preserve face, body shape, pose and identity.【707002318957576†L1251-L1267】
* Builds a prompt that locks the subject and allows changes only to
  clothing, matching lighting and shadows, and preserving the background.
* Suggests `size=1024x1536`, `quality=medium`, `background=opaque`.
* Flags identity preservation as a QA risk and notes that manual review
  may be needed for likeness rights.

## Source Anchors and Update Policy

All guidance in this package is derived from OpenAI’s official API
documentation and prompting cookbook.  Key references include:

* The **Image Generation API guide** for parameter constraints,
  fidelity behaviour and limitations【393341189291105†L2652-L2655】【393341189291105†L2679-L2708】.
* The **GPT Image Generation Models Prompting Guide** for prompting
  fundamentals, use‑case patterns and example briefs【707002318957576†L728-L801】.
* Additional sections from the prompting guide covering UI mockups,
  scientific visuals, slides and charts, product extraction, marketing
  creatives, style transfer, and virtual try‑on【707002318957576†L1091-L1104】【707002318957576†L1121-L1146】【707002318957576†L1336-L1342】【707002318957576†L1375-L1379】【707002318957576†L1253-L1267】.

The skill should be revised when the official documentation or model
behaviour changes.  If new features (e.g., transparent backgrounds or
additional quality levels) become available, they must be incorporated
into `PARAMETER_POLICY.md` and the relevant workflows.  Conversely, if
features are deprecated, update the non‑goals and flag them in
`OPEN_QUESTIONS.md`.