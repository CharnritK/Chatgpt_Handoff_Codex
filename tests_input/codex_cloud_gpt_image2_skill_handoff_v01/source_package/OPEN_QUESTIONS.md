# Open Questions and Future Research Areas

This file collects unresolved decisions, conflicts, and potential research topics for future iterations of the GPT Image 2 skill.  It serves as a backlog for version 0.2 and beyond.  Current assumptions are explicitly called out to guide future work.

## Assumptions Made in v0.1

1. **Model Default and Supported Parameters** – We assume `gpt-image-2` is the default and only model supported for generation and editing.  We also assume that the `input_fidelity` parameter is not applicable to this model【393341189291105†L2652-L2655】.  If future model versions introduce additional parameters or support transparent backgrounds, the parameter policy will need to be updated.

2. **Parameter Ranges** – Size constraints (maximum edge 3840 pixels, aspect ratio ≤ 3:1, pixel count limits) and quality settings are based on the current API documentation【393341189291105†L2679-L2708】.  Should the API expand (e.g. 4K outputs become fully supported), the defaults will need to be revisited.

3. **Safety Policy Enforcement** – This package references high‑level content guidelines without quoting the full OpenAI content policy.  We assume that future changes to OpenAI’s policies will be communicated and that the safety/IP guardrails file will be updated accordingly.

4. **Use‑Case Coverage** – We selected a set of common use cases (infographics, marketing, UI mockups, etc.) from the OpenAI prompting guide and left others (e.g. video or animation) out of scope.  New categories may emerge in v0.2.

5. **No Deep Research** – The initial version relies solely on the official OpenAI documentation and the provided context.  Competitor analysis, legal research, and user studies have not been performed.

## Open Questions

1. **Model Reliability and Limitations** – How consistent is `gpt-image-2` across multiple generations?  The documentation notes limitations with text rendering, consistency, and composition【393341189291105†L2743-L2749】.  Future work could benchmark the model’s reliability and inform more specific iteration strategies.

2. **Multi‑Turn Context Handling** – The skill currently treats each request in isolation.  How should it handle long‑term context, preferences, or memory across sessions?  Should a state management system be introduced?

3. **External Data Integration** – For tasks like infographics or data visualisations, users may expect real data.  How can the skill integrate with external data sources securely?  Should it rely on user‑provided numbers or call external APIs with user permission?

4. **Commercial and Legal Guidance** – The safety and IP guardrails emphasise caution around copyrighted material, brands, and likeness.  What level of legal or licensing assistance should the skill provide?  Should it integrate a database of common trademarks or rely on user self‑attestation?

5. **Competitive Benchmarking** – How does `gpt-image-2` compare to other image generators like Midjourney, Ideogram, Firefly, Canva, and SDXL in specific use cases?  Conducting a benchmark could refine default parameter choices and prompt strategies.

6. **Bias and Fairness** – What are the biases inherent in `gpt-image-2` outputs (e.g. representation of race, gender, cultural settings)?  Research is needed to develop fairness metrics and mitigation tactics for image generation.

7. **User Experience and Feedback** – How well do users understand and follow the prompt structure?  Future iterations may incorporate interactive UI components or dynamic question flows.  User testing could inform improvements.

8. **Automated Image Scoring** – The QA rubric is currently manual.  Could machine vision techniques be used to automatically check prompt adherence, text accuracy, and consistency?  This would require training data and may raise further safety considerations.

9. **Integration with Other Modalities** – The skill is scoped to single images.  Future versions might handle video, animation, or 3D content.  How would the prompt schema and parameter policy extend to these modalities?

10. **Cost Estimation and Quota Management** – The skill does not account for API costs or user quotas.  Users might appreciate guidance on cost for different quality settings or sizes.  Should the skill integrate cost estimates and recommend less expensive options when appropriate?

## Suggested Research Priorities for v0.2

1. **Reliability Testing** – Create a benchmark set of prompts and measure the variation in output quality, text accuracy, and drift across multiple generations.  Use this to refine iteration guidance.

2. **Competitor Analysis** – Explore other image generation models for common tasks and document comparative strengths and weaknesses to inform prompt strategies and parameter defaults.

3. **Legal/IP Review** – Collaborate with legal experts to refine guardrails around trademark use, likeness rights, and fair use.  Provide clearer guidance to users on what is permitted.

4. **Bias Audit** – Conduct an audit of generated images to identify demographic and cultural biases, then propose mitigation strategies.

5. **User Testing and UX Design** – Engage target users (business analysts, marketers, designers) to test the skill’s question flow and outputs.  Incorporate feedback to improve clarity and efficiency.

6. **Safety Automation** – Investigate automated detection of sensitive content and potential IP infringements in images using computer vision.  Develop prototypes for integrated safety checks.

7. **Expanded Use Cases** – Consider adding support for storyboarding, video frames, generative art, or other creative tasks if the underlying models evolve.
