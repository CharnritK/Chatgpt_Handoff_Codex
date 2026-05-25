# Iteration Guide

Iterative refinement is often necessary to achieve high‑quality
outputs.  gpt‑image‑2 responds best when each iteration introduces a
single, clear change.  This guide provides a methodical approach to
improving images when the initial result is unsatisfactory.

## 1. Diagnose the Issue

1.1 **Evaluate with the QA rubric**.  Identify which dimensions scored
     below 4.  Focus on the lowest score first.

1.2 **Understand why**.  Compare the compiled prompt with the image.
     Determine whether the problem stems from ambiguous wording,
     missing details, conflicting constraints, or model limitations
     (e.g., small text rendering【393341189291105†L2743-L2749】).

1.3 **Check constraints**.  Ensure that the “Must Preserve” and
     “Negative Constraints” sections were explicit.  Failure to
     preserve identity or labels often results from not restating
     invariants【707002318957576†L777-L783】.

## 2. Isolate One Change

2.1 **Select a single variable to modify**.  Examples:

* Text legibility: Increase font size or simplify copy.
* Composition: Reposition elements or adjust framing.
* Lighting: Specify a different time of day or mood.
* Style: Clarify the desired medium (watercolor vs digital art).

2.2 **Avoid combining changes**.  Do not modify lighting and text in
     the same iteration; this makes it hard to attribute improvements.

2.3 **Reinforce preserved elements**.  Repeat the list of elements
     that must stay the same to prevent drift during refinement【707002318957576†L777-L783】.

## 3. Update the Prompt

3.1 **Add or adjust details**.  For example, “increase the font size
     and place it at the bottom‑right corner” or “shift the subject
     slightly left to create more negative space.”

3.2 **Remove extraneous qualifiers**.  If the initial prompt included
     unnecessary adjectives, strip them out to reduce confusion.

3.3 **Reiterate constraints**.  Include the same “Must Preserve” and
     “Negative Constraints” sections from the previous prompt unless
     changes are intended.  This reduces drift【707002318957576†L796-L801】.

3.4 **Check parameter adjustments**.  Consider increasing quality or
     changing size for improved text clarity or detail.

## 4. Generate and Evaluate Again

4.1 **Run the revised prompt** via the downstream system.

4.2 **Evaluate** using the QA rubric.  If the issue is resolved and no
     new problems arise, you may accept the result or move to the next
     issue.

4.3 **Repeat** the isolate–update–evaluate cycle until the image
     passes all QA dimensions or further iterations yield diminishing
     returns.

## 5. When to Restart or Stop

* **Misaligned concept** – If multiple iterations fail to steer the
  image toward the desired concept, start over with a clearer prompt
  and more explicit constraints.
* **Model limitation** – Some issues (e.g., extremely detailed
  diagrams, perfect text placement) may be beyond current model
  capabilities【393341189291105†L2743-L2749】.  Consider alternative
  approaches such as manual design or splitting the task.
* **Cost or time constraints** – Set a maximum number of iterations
  based on budget.  If exceeded, recommend manual editing.
* **Policy or safety violation** – If the content triggers content
  filters or legal concerns, stop immediately and consult a human
  reviewer.

## Examples

**Example 1 – Improving Text Clarity**

* **Issue:** The billboard text “Fresh and clean” appears distorted.
* **Change:** Increase font size and simplify kerning instruction.
* **New prompt addition:** `Typography: larger size, bold sans‑serif, centered; ensure text is fully legible`.
* **Reinforce:** Repeat “No extra text” and “Preserve product appearance.”

**Example 2 – Fixing Composition**

* **Issue:** The diagram’s labels overlap the arrows.
* **Change:** Specify that labels should be placed outside the arrows with clear spacing.
* **New prompt addition:** `Place labels adjacent to arrows with a small gap; do not overlap lines or arrows`.
* **Reinforce:** Repeat the list of required labels and the clean layout constraint.