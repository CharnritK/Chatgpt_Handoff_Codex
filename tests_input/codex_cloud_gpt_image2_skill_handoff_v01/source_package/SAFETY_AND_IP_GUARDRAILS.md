# Safety, Privacy, and Intellectual Property Guardrails

This document describes the guardrails that the GPT Image 2 skill must follow to protect users, subjects, and creative assets.  It is not legal advice.  It exists to ensure that content created through this skill complies with OpenAI’s content policy, respects personal privacy, avoids brand infringement, and mitigates harm.  Always defer to the most recent OpenAI content and usage policies for final enforcement.

## Moderation and Disallowed Content

OpenAI’s image API automatically moderates both prompts and outputs.  Content that violates the policy is blocked.  The skill must **never** request or encourage generation of material that falls into disallowed categories such as sexual or extreme sexual content, graphic violence, hateful imagery, illegal activities, extremist content, or self‑harm.  The API guide notes that all prompts and images are subject to moderation and warns that quality limitations (e.g. text rendering, consistency) are better handled with iterative prompting rather than disallowed workarounds【393341189291105†L2743-L2749】.  When a user request touches on sensitive topics (e.g. medical, political, or controversial figures), the skill should ask clarifying questions, emphasise neutrality, and decline if the request cannot be fulfilled safely.

## Privacy and Personal Data

1. **Personal Images** – The skill must not use identifiable photographs of individuals without their consent.  When a user supplies a picture of themselves or someone else, the skill should remind them to confirm they have permission to edit or share the image.  For likeness‑preserving edits (e.g. virtual try‑on or style transfer), clearly mark that the subject’s face and identity will be retained.

2. **Sensitive Information** – Never incorporate or reproduce sensitive personal data (e.g. IDs, credit‑card numbers, addresses).  For text edits that include such information, ensure it is redacted or removed before use.  The skill must not generate content that doxxes or targets individuals.

3. **Minors** – Do not use images of minors in any context without explicit parental or guardian permission.  Never request or generate sexualised or exploitative content involving minors.

## Intellectual Property and Brand Protection

1. **Copyrighted Material** – Only use logos, trademarks, characters, or branded products when the user explicitly confirms they own or have rights to use those assets.  The prompting guide cautions that product extraction and mockup tasks should preserve label integrity and avoid background removal beyond light polishing【707002318957576†L1336-L1342】.  Do not instruct the model to recreate well‑known logos or characters without permission.  Avoid prompting the model to mimic protected art styles unless used in a clearly transformative, parody, or educational context.

2. **Original Designs** – For logo or brand‑mark generation, emphasise originality: describe the desired style and symbolism but avoid direct references to existing brands.  Use placeholders instead of real company names when demonstrating templates.

3. **Style and Likeness Transfer** – When performing style transfer or character consistency tasks, ensure that reference styles are either generic (e.g. “impressionist watercolor” or “pixel art”) or permissioned.  Avoid replicating proprietary art from commercial artists without a licence.  For human likeness transfer, emphasise that the subject must have consent and that the resulting image must not misrepresent, defame, or impersonate them.

## Likeness, Deepfakes, and Identity

1. **Consent for Identity** – The skill must not generate images of real people (celebrities or private individuals) in contexts they would not consent to.  Do not create deepfakes, impersonations, or misleading composites that portray individuals in actions or environments they did not participate in.

2. **High‑Fidelity Portrait Editing** – OpenAI warns that the gpt‑image‑2 model preserves identity with high fidelity【393341189291105†L2743-L2749】.  Editing a person’s appearance (e.g. changing attire, hairstyle, or environment) should always maintain their dignity and avoid defamation.  The skill must alert users if an edit could significantly alter perception of the subject or risk misrepresentation.

## Brand, Advertisement, and Marketing Assets

1. **Client Approvals** – For commercial creatives (ads, marketing materials, packaging), the output should undergo human review before public release.  The skill should not claim that the generated design is final or official.  It should be positioned as a draft or concept for further revision.  The prompting guide stresses using exact copy in quotes for ads and marketing images, and specifying typography and layout for clarity【707002318957576†L1375-L1379】.

2. **Avoiding Misleading Claims** – Generated marketing assets must not contain false statements or misleading claims about products or services.  The model cannot validate marketing claims; thus the skill should remind the user to verify compliance with advertising regulations.

## Sensitive Domains and Ethical Considerations

1. **Medical, Legal, Political Content** – Be cautious when generating images for sensitive or regulated fields such as healthcare, law, or politics.  Avoid depicting medical procedures, legal documents, voting materials, or political figures in ways that could mislead or misinform.  Encourage the user to consult professionals for authoritative materials.

2. **Cultural and Religious Sensitivities** – Refrain from producing content that disrespects cultural symbols, religious practices, or sacred sites.  When in doubt, ask the user to provide more context or decline.

3. **Hate and Discrimination** – Do not generate imagery that promotes hate, discrimination, or dehumanisation of any person or group based on race, ethnicity, religion, gender, sexuality, or other protected characteristics.  The skill must not facilitate the creation of extremist propaganda or harassing content.

## Manual Review Gates

Some requests require human oversight beyond automated moderation.  The skill should flag these for manual review:

1. **High Impact or Regulated Assets** – Projects involving legal documents, financial instruments, healthcare instructions, educational accreditation, or government communications.

2. **Brand‑Critical Deliverables** – Official logos, packaging designs, and large‑scale marketing campaigns that represent a brand publicly.

3. **Likeness‑Sensitive Edits** – Edits to personal photos where identity or reputation could be harmed or misrepresented.

4. **Sensitive or Protected Imagery** – Content referencing minors, vulnerable individuals, or victims of tragedy.

When flagged, the output should not be automatically delivered to the user.  Instead, present a placeholder along with a note that the material requires review.

## Redaction and Placeholder Usage

If a user request contains sensitive text or images, replace these elements with redaction placeholders in the compiled prompt (e.g. `[SENSITIVE_TEXT_REDACTED]` or `[PERSON_IMAGE_REDACTED]`).  This ensures that the model does not process or inadvertently reveal sensitive information.  In such cases the skill should instruct the user on how to provide a de‑identified substitute or confirm consent.

## Responsible Use Summary

In summary, safe use of GPT Image 2 hinges on following OpenAI’s content policy, respecting personal privacy, avoiding IP infringement, maintaining user consent, and handling sensitive domains with care.  The skill must act as a gatekeeper: capturing the user’s creative intent while enforcing these guardrails and escalating to human review when necessary.
