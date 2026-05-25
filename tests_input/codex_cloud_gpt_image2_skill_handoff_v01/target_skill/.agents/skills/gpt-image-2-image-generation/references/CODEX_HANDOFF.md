# Codex Handoff for GPT Image 2 Skill

This document provides guidance for a coding assistant or developer implementing the GPT Image 2 skill as a reusable software package.  The skill described in this repository converts high‑level user requests into structured prompts and parameter recommendations for the `gpt-image-2` model.  It does **not** perform image generation itself; instead, it prepares inputs for the appropriate OpenAI Image API or Responses API call.  Developers should rely on the official OpenAI API documentation for all API interactions.

## Project Context

The skill package consists of several Markdown files containing specifications, procedures, and templates.  It is designed as the specification layer for a future agent or API wrapper.  The code to implement the skill should:

1. **Read the specification files.**  Each file defines an aspect of the skill (instructions, workflow SOP, intent routing, prompt compiler, parameter policy, reference image policy, QA rubric, iteration guide, safety/IP guardrails, evaluation tests, open questions).

2. **Implement core functions.**  Key functions include:
   - `classify_request(user_input) -> route`: Determine which use case route the input belongs to based on `INTENT_ROUTER.md`.
   - `collect_missing_info(route, user_input) -> questions`: Identify essential missing information using `WORKFLOW_SOP.md` and `PROMPT_COMPILER.md`.
   - `compile_prompt(route, user_input, answers) -> prompt`: Build the structured prompt following the schema defined in `PROMPT_COMPILER.md` and templates in `PROMPT_LIBRARY.md`.
   - `recommend_parameters(route, context) -> params`: Choose model, size, quality, background, number of variants, and output format based on `PARAMETER_POLICY.md` and API constraints【393341189291105†L2679-L2708】.
   - `apply_reference_policies(images, route) -> image_roles`: Assign roles to uploaded images according to `REFERENCE_IMAGE_POLICY.md` and enforce preservation/change rules.
   - `generate_QA_checklist(route, prompt) -> checklist`: Use `QA_RUBRIC.md` to create a list of evaluation points.
   - `plan_iteration(route, issues) -> next_steps`: Suggest iterative improvements per `ITERATION_GUIDE.md`.
   - `enforce_safety(prompt, context) -> result`: Check for content that triggers the guardrails in `SAFETY_AND_IP_GUARDRAILS.md` and either allow, request review, or refuse.

3. **Expose a high‑level API** such as `prepare_image_request(user_request) -> {classification, compiled_prompt, parameters, QA, iteration}`.  The function should handle the entire flow: classification, missing information, prompt compilation, parameter recommendation, QA preparation, and risk flagging.  It should not call the OpenAI image API directly; that is left to the downstream system.

## Acceptance Criteria

1. **Functional completeness** – All core functions must adhere to the behaviours and constraints described in the specification files.  For example, the function `recommend_parameters` must respect size constraints and disallow `input_fidelity` for `gpt-image-2`【393341189291105†L2652-L2655】.

2. **Safety enforcement** – The implementation must check user inputs and compiled prompts against the safety and IP guardrails.  Requests that violate policy must be refused with a clear explanation.

3. **Modularity** – Functions should be modular to facilitate updates.  The classification logic, prompt compilation, parameter policy, and QA rubric should be decoupled so that changes to one do not break others.

4. **Test coverage** – Use the test cases in `EVALUATION_TESTS.md` to validate functionality.  The implementation should correctly handle at least 20 test scenarios, including classification, prompt generation, parameter recommendation, and refusal of disallowed content.

5. **Documentation** – The code repository should include clear README or docstrings summarising how to integrate the skill and how to update the spec files when OpenAI policies evolve.

## Non‑Goals

1. **Image Generation** – Do not implement calls to OpenAI’s image generation endpoints in this layer.  That will be added by a higher‑level orchestrator once the skill is stable.

2. **External Data Retrieval** – The skill does not fetch or verify external facts (e.g. real weather data, product specs).  If a user request requires external facts, ask the user to provide them or use separate data services.

3. **Deep Safety Analysis** – The skill enforces baseline safety guardrails but does not perform exhaustive legal review.  Users and organisations remain responsible for final compliance.

## Implementation Steps

1. **Set up a repository** – Create a new code repository (e.g. on GitHub) containing the specification files (copy the contents of `/gpt-image-2-skill` into a `spec/` folder) and a `src/` folder for implementation.

2. **Load specifications** – Write utilities to load and parse the Markdown spec files.  For example, `IntentRouter` might read `INTENT_ROUTER.md` and build a classifier using keyword matching and heuristics.

3. **Design data structures** – Define classes or data types for requests, prompts, parameters, reference images, and QA checklists.  Use typed objects (e.g. Python `dataclass`) to ensure correctness.

4. **Implement core functions** – Follow the behaviours defined above and cross‑reference the spec files.  Ensure each function has unit tests referencing the evaluation cases.

5. **Create a demonstration script** – Build a CLI or simple web interface to test the skill.  The demonstration should accept a user request, optionally upload images, and return the classification, prompt, parameters, QA items, and flagged issues.

6. **Integrate tests** – Write tests based on `EVALUATION_TESTS.md`.  A test harness can simulate user inputs, call the skill functions, and assert outputs.  Document how to run these tests.

## Risks and Mitigations

1. **Ambiguous Requests** – Users may provide incomplete information or ambiguous instructions.  The skill should handle this gracefully by asking targeted clarifying questions or making a reasonable default assumption where documented.

2. **Specification Drift** – OpenAI’s API and policies may change.  Mitigation: store the spec files separately and design the implementation to reload them at runtime.  Monitor OpenAI documentation for updates and adjust the spec accordingly.

3. **Over‑fitting the Templates** – The prompt templates may not cover all creative use cases.  Encourage modularity: if a request does not fit existing routes, classify as `other` and fallback to the general prompt structure.

4. **Safety False Positives** – Guardrails may block benign content.  The skill should allow human override or provide a safe alternative suggestion.

## Next Steps After Implementation

Once the core skill is implemented and passes the evaluation tests, integrate it into a broader system that can:

1. Accept uploaded images and manage image storage.
2. Invoke OpenAI’s Image API or Responses API with the compiled prompt and recommended parameters.
3. Handle asynchronous image generation and deliver results to the user.
4. Capture user feedback to refine the skill iteratively.

The handoff does not include these steps.  They will be addressed in subsequent phases.
