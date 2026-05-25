# Intent Router

The intent router maps a user’s request to a specific image workflow.
Choosing the correct route ensures that the prompt compiler and
parameter policy apply the right patterns.  The table below lists
supported routes with their required inputs, optional inputs, prompt
priorities, typical QA risks, and example user requests.

## Routes Overview

| Route | Required Inputs | Optional Inputs | Prompt Priorities | QA Risks | Example Requests |
|------|----------------|-----------------|-------------------|---------|------------------|
| **text_to_image** | `user_goal`, `output_use_case`, `visual_style`, audience | `size_preference`, `quality_preference`, `constraints` | Clearly describe the scene, subject, and key details.  Include intended use (ad, infographic, poster) to set polish level【707002318957576†L728-L739】.  Use quality cues sparingly【707002318957576†L746-L759】. | Vague descriptions, conflicting stylistic cues, unrealistic compositions. | “Generate a serene watercolor of a mountainside cabin at sunset.” |
| **image_edit** | `source_images` (base), `user_goal`, `must_preserve`, `must_change` | `mask`, `size_preference`, `quality_preference` | State the change explicitly (“add/move/remove X”) and list everything that must remain unchanged, including identity, geometry and layout【707002318957576†L777-L783】. | Identity drift, over‑editing, unpreserved background, unintended style changes. | “Remove the streetlight from this photo without changing anything else.” |
| **image_composite** | Multiple `source_images`, description of each image’s role, desired composition | `size_preference`, `quality_preference` | Reference images by index and describe how to combine them【707002318957576†L791-L795】.  Specify scale, perspective and lighting alignment. | Misaligned scale, inconsistent lighting, unrealistic shadows or merges. | “Combine Image 1 (person) and Image 2 (city skyline) so the person stands in front of the skyline at night.” |
| **style_transfer** | `source_images` (base + style), clear instruction of what changes | `size_preference`, `quality_preference` | Describe style cues to preserve (palette, texture, brushwork) and content to change【707002318957576†L1221-L1224】.  Add constraints like “no extra elements.” | Style overrides content, added artifacts, drift into new themes. | “Apply the oil‑painting style of Image 2 to the portrait in Image 1.” |
| **product_mockup** | Product image, desired output context (catalog, ad), preserve label details | `size_preference`, `quality_preference` | Keep background opaque and specify clean silhouette with no fringing.  Ask for light polishing and contact shadow【707002318957576†L1336-L1341】. | Poor edge quality, blurred labels, transparent backgrounds (unsupported). | “Extract this shampoo bottle onto a white background with a subtle shadow.” |
| **ui_mockup** | `user_goal`, target platform (mobile/desktop), key UI elements | `size_preference`, `quality_preference`, `constraints` | Describe the product as if it exists, focusing on layout, hierarchy and real interface elements.  Avoid concept‑art language【707002318957576†L1091-L1104】. | Cluttered layout, illegible text, unrealistic interaction patterns. | “Design a farmers’ market app screen with a list of vendors and specials.” |
| **infographic** | Topic, audience, required data/labels | `size_preference`, `quality_preference` | Define the objective and audience.  Specify components, labels, arrows, and ask for clean layout and high quality for dense text【707002318957576†L1121-L1143】. | Overloaded text, cramped diagrams, inaccurate labeling. | “Create a flowchart explaining cellular respiration for high school students.” |
| **ad_creative** | Product/service description, tagline, target mood | `source_images` (optional), `size_preference`, `quality_preference` | Treat as a creative brief: include brand, audience, culture, concept and composition.  Quote exact copy and specify typography【707002318957576†L1375-L1379】. | Misplaced or duplicated text, off‑brand style, IP infringement. | “Design a billboard mockup for our shampoo with the tagline ‘Fresh and Clean’.” |
| **logo_brand** | Brand name, values, desired style (e.g., modern, minimalist) | Color palette, forbidden motifs | Emphasize uniqueness and clarity.  Outline brand personality and avoid infringing trademarks.  Describe shapes, typography and symbolism. | Generic or plagiarised marks, unreadable designs, cultural missteps. | “Create a simple, modern logo for a fintech startup called ‘VeloPay’.” |
| **photorealism** | Subject, setting, camera perspective | Lighting/mood, texture details | Include cues like “photorealistic,” “real photograph” or similar to trigger the model’s photorealistic mode.  Define framing and lighting【707002318957576†L746-L770】. | Artificial textures, uncanny faces, inconsistent lighting. | “Generate a photorealistic image of a 1960s diner interior lit at golden hour.” |
| **character_consistency** | Base image of the character, new scenario | `size_preference`, `quality_preference` | Lock identity and key attributes (face, pose, expression) and specify the new scene.  Reiterate preservation rules on each iteration. | Drifted likeness, incorrect pose, inconsistent clothing. | “Place this hero character in a medieval castle while keeping their face and outfit the same.” |
| **virtual_try_on** | Base image of person, multiple clothing images | `size_preference`, `quality_preference` | Lock identity and ask only to change garments.  Fit clothing naturally to body and match lighting/shadows【707002318957576†L1253-L1267】. | Clothes floating, wrong fit, changed face or pose. | “Dress this woman with the supplied jacket and boots while preserving her pose and expression.” |
| **scientific_visual** | Lesson objective, required components, labels | `size_preference`, `quality_preference` | Treat like an instructional design brief: define audience, objective and visual format.  Use clean iconography, arrows and white space【707002318957576†L1121-L1146】. | Missing components, poor label readability, inaccurate depiction. | “Draw a labeled diagram of the water cycle for elementary students.” |
| **slide_chart_visual** | Slide title, data points, desired charts/diagrams | `size_preference`, `quality_preference` | Name the artifact (e.g., pitch‑deck slide), specify layout and include exact text and numbers【707002318957576†L1165-L1199】. | Hard‑to‑read text, misaligned charts, generic stock art. | “Create a fundraising slide with a TAM/SAM/SOM diagram and market growth chart.” |
| **other** | `user_goal` | `source_images`, preferences | When the request doesn’t match any route, collect more details and choose the closest route.  Summarise the uncertainty. | Misclassification, incomplete prompt, unhandled features. | “Design an abstract tattoo based on my favourite poem.” |

## How to Apply the Router

1. **Parse the request** for keywords and intent markers.  If the user
   mentions editing, composites or style references, those routes take
   priority over pure generation.
2. **Consider the presence of images**.  If the user uploads one or
   more images, treat the task as an edit, composite or style transfer
   unless it’s clearly for reference only.
3. **Ask clarifying questions** when the route is ambiguous.  For
   example, if the user says “make it more lively” about a picture,
   ask whether they want to add elements, change lighting, or perform
   style transfer.
4. **Record the decision** in the output as `task_classification` and
   proceed to the prompt compiler.