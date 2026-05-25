# Workflow Standard Operating Procedure

This file describes the standard operating procedure (SOP) for
processing requests with the GPT Image 2.0 Skill.  The SOP guides the
agent from initial intake through prompt compilation, parameter
recommendations, quality assurance and iteration.

## 1. Capture User Intent

1.1 **Listen actively**.  Let the user describe their goal in their own
     words.  Encourage them to include subject, scene, use case and
     audience.

1.2 **Identify missing information**.  If the request lacks a
     critical element (e.g., what text to render, desired style, what
     to preserve), ask a focused question.  Do not ask for
     unnecessary details.

1.3 **Collect reference images**.  If the user supplies images,
     capture them and ask the user to describe their role (base image,
     style reference, subject reference, product reference, layout
     reference, mask)【707002318957576†L1253-L1267】.

## 2. Classify the Task

2.1 **Use the intent router** to map the request to a predefined
     route: text‑to‑image, image edit, image composite, style transfer,
     product mockup, UI mockup, infographic, ad creative, logo/brand
     mark, photorealism, character consistency, virtual try‑on,
     scientific/educational visual, slides/charts, or other.

2.2 **If multiple routes apply**, choose the dominant one.  For
     example, a request to “explain a scientific concept in slide form”
     routes to **slides/charts** rather than general infographics.

2.3 **If the request is novel**, choose “other” and ask additional
     questions to determine the closest match.

## 3. Ask Only Essential Questions

3.1 **Purpose and audience** – Who will see the image and where will
     it be used?  This affects style and polish.【707002318957576†L1091-L1104】

3.2 **Subject and scene** – What is the main subject?  What is the
     environment or background?  For diagrams, what components must
     appear?【707002318957576†L1121-L1146】

3.3 **Text** – Does the image need specific text?  Ask for exact
     copy and typography constraints.  Remind the user that text in
     images should be quoted and spelled out letter‑by‑letter if
     unusual【707002318957576†L785-L789】.

3.4 **Preserve vs change** – Clarify what must remain unchanged
     (identity, layout, brand elements, geometry) and what should
     change (add objects, remove items, apply style)【707002318957576†L1253-L1267】.

3.5 **Constraints** – Ask for negative constraints (no watermarks,
     no logos, no extra text) and any safety or branding considerations.

3.6 **Preferences** – Determine size and quality preferences.  Offer
     “auto” defaults when unspecified.  Remind users that
     gpt‑image‑2 cannot produce transparent backgrounds【393341189291105†L2671-L2675】.

## 4. Compile the Prompt

4.1 **Follow the canonical schema** in `PROMPT_COMPILER.md`.  Always
     order the prompt as scene/context → subject → key details → text
     → constraints.  Use line breaks or JSON‑like tags for clarity
     when complex【707002318957576†L735-L744】.

4.2 **Quote literal text** and spell out unusual words.

4.3 **Label reference images** (e.g., “Image 1: base scene; Image 2:
     style reference”) and specify how they interact【707002318957576†L791-L795】.

4.4 **Include preserve/change directives** and negative constraints.

4.5 **Avoid over‑specification**.  Provide only the details needed to
     achieve the user’s goal; extraneous adjectives can confuse the
     model.

## 5. Recommend Parameters

5.1 **Model** – Use `gpt-image-2` for all tasks unless otherwise
     specified.  Do not expose `input_fidelity` for this model【393341189291105†L2652-L2655】.

5.2 **API surface** – Choose “Image API” for single image requests and
     “Responses API” when the user expects a back‑and‑forth conversation
     with multiple images【333239311742689†L53-L68】.

5.3 **Size** – If the user specifies a size, ensure it meets the
     constraints: max edge ≤ 3840 px, both dimensions multiples of 16,
     aspect ratio ≤ 3∶1, total pixels between 655k and 8.29M
     【393341189291105†L2700-L2708】.  Otherwise select a common preset:
     1024×1024 (square), 1536×1024 (landscape) or 1024×1536 (portrait)
     【393341189291105†L2679-L2696】.

5.4 **Quality** – Recommend `low` for quick drafts, `medium` for
     general use, and `high` when the image contains small text,
     detailed diagrams or needs superior fidelity【393341189291105†L2717-L2723】.

5.5 **Number of variants** – Default to one.  Offer more only when the
     user intends to compare options; note that each variant incurs
     additional cost【333239311742689†L96-L110】.

5.6 **Background** – For gpt‑image‑2, backgrounds must be opaque.
     Warn users that transparent backgrounds are unsupported【393341189291105†L2671-L2675】.

5.7 **Format and compression** – Default to PNG.  Suggest JPEG for
     faster generation or when compression is required; mention the
     `output_compression` parameter when appropriate【393341189291105†L2724-L2734】.

## 6. Generate or Edit Route Decision

6.1 For **text‑to‑image** routes, call the `images.generate` endpoint in
     the Image API.

6.2 For **edit** or **composite** routes, call the `images.edit`
     endpoint with the base image(s) and optional mask.  When multiple
     images are provided, confirm how they should be combined.

6.3 For multi‑turn conversational workflows (e.g., iterative
     refinement via chat), use the Responses API and rely on built‑in
     image tools.

6.4 The skill itself does not perform these calls; it simply makes
     recommendations for the calling agent.

## 7. Quality Assurance

7.1 **Load the QA checklist** from `QA_RUBRIC.md`.  Each dimension has
     scoring criteria from 1–5.

7.2 **Before generating**: ensure the prompt is unambiguous and meets
     the guidelines for the selected use case.

7.3 **After generation** (performed by the downstream system): score
     the output.  Identify which dimensions fall below the pass
     threshold (typically ≥ 4/5 for production).  Document any
     deviations such as unclear text, drifted style or brand issues.

7.4 **Record moderation status**.  Confirm that the prompt and image
     passed OpenAI’s content policy filter【393341189291105†L2743-L2749】 and
     that any flagged content has been reviewed.

## 8. Iterate with One‑Change‑at‑a‑Time Refinements

8.1 **Diagnose**: Identify the single most important flaw (e.g.,
     illegible text, wrong perspective, changed identity).

8.2 **Preserve successes**: Note what worked well in the current
     output and reiterate those aspects in the next prompt (e.g., “keep
     the lighting and color grading from the previous image”).

8.3 **Update the prompt**: Apply a targeted change (e.g., “increase
     font size,” “move the logo to the bottom-right corner”) without
     introducing new themes or objects【707002318957576†L796-L801】.

8.4 **Repeat**: Re‑run the generation through the downstream system and
     revisit QA.  Stop iterating when the output meets the required
     quality or when manual review decides no further improvements are
     cost‑effective.

## Stop Conditions and Escalation

* **Satisfied user** – When the user confirms the output meets their
  goals, end the session.
* **Exceeded cost/time budget** – If iterations are costing too much
  or taking too long, pause and recommend manual design work.
* **Policy or safety violation** – If the request or output violates
  content policy, refuse and explain the reason【393341189291105†L2743-L2749】.
* **IP/Brand/Likeness risk** – Escalate to human reviewers for
  high‑stakes content such as logos, brand marks, celebrity images,
  likeness edits or regulated products.