# Parameter Policy

The parameter policy establishes default values and decision rules for
gpt‑image‑2.  These rules ensure that generated requests are valid
according to the OpenAI Image API and provide sensible trade‑offs
between cost, latency and quality.

## Default Model

* **Model:** Always use `gpt-image-2` unless instructed otherwise.
* **Omit `input_fidelity`:** For gpt‑image‑2, the API does not allow
  changing `input_fidelity`【393341189291105†L2652-L2655】.  The model
  automatically processes all image inputs at high fidelity.  Do not
  expose this parameter to users.

## API Surface Selection

* **Image API** – Use this endpoint for single, standalone
  generations or edits.  It supports `images.generate` (text →
  image) and `images.edit` (image + prompt → image).
* **Responses API** – Use this surface when the task involves a
  conversation with multiple messages or iterative refinement.  It
  exposes image generation as a tool and supports context retention.

## Size

The `size` parameter controls the dimensions of the output.  gpt‑image‑2
accepts any resolution that meets these constraints【393341189291105†L2679-L2708】:

* Maximum edge ≤ 3840 px.
* Both width and height must be multiples of 16 px.
* Aspect ratio ≤ 3∶1.
* Total pixels between 655,360 and 8,294,400 (approx. 0.65 MP to 8.29 MP).

### Preset Sizes

Preset names are recommended for simplicity.  Use them when users do
not specify exact dimensions.

| Preset | Resolution | Use Case |
|-------|-----------|---------|
| **square** | `1024x1024` | Quick drafts, icons, simple compositions |
| **portrait** | `1024x1536` | Mobile UI, infographics, vertical posters |
| **landscape** | `1536x1024` | Web banners, charts, wide shots |
| **2K square** | `2048x2048` | Higher resolution drafts |
| **2K portrait** | `1152x2048` | High‑res vertical layouts |
| **4K landscape** | `3840x2160` | Large displays (experimental) |
| **4K portrait** | `2160x3840` | Large vertical displays (experimental) |
| **auto** | `auto` | Let the model choose dimensions based on the prompt |

Experimental sizes (above 2560×1440) should be used with caution and
not by default【393341189291105†L2717-L2723】.

## Quality

The `quality` parameter controls rendering fidelity and cost【393341189291105†L2717-L2723】:

* **low** – Use for quick drafts, thumbnails and iterative exploration.
  Lowest cost and fastest latency.  Suitable when text is minimal or
  readability is not critical.
* **medium** – Default for most use cases.  Balances fidelity and
  performance.  Recommended for marketing creatives, UI mockups,
  product mockups and standard diagrams.
* **high** – Use for outputs with small text, dense diagrams, or
  photographic realism.  More tokens and higher cost.  Recommended
  for infographics, detailed scientific diagrams and final marketing
  assets【707002318957576†L1121-L1146】.
* **auto** – Let the API choose quality based on the prompt; use
  sparingly when unsure.

## Number of Variants

The `n` parameter specifies how many images to generate per request.
Default to 1.  When the user needs comparison options, offer 2–3.  Be
aware that each variant multiplies cost and may increase latency.

## Background

For gpt‑image‑2, the `background` parameter accepts `opaque` or
`auto`【393341189291105†L2671-L2675】.  Transparent backgrounds are not
supported.  Use `opaque` when editing product photos and other
subjects requiring a consistent backdrop.

## Output Format

The API returns base64‑encoded image data.  Choose the format
depending on downstream needs【393341189291105†L2724-L2734】:

* **png** (default) – Lossless; good for diagrams, charts and
  screenshots; larger file sizes.
* **jpeg** – Lossy; smaller file sizes; recommended when speed is
  important.  Use the `output_compression` parameter to set
  compression percentage (0–100).  For example, `output_compression=50`
  compresses to roughly half size.
* **webp** – An alternative to JPEG with better compression at similar
  quality.  Supported by modern browsers.

## Compression

When using JPEG or WebP, set `output_compression` between 0 and 100.
Higher values reduce file size but may degrade quality.  Avoid
compressing diagrams or text‑heavy images.

## Moderation and Safety

The API includes a `moderation` parameter controlling content
filtering【393341189291105†L2751-L2763】.  Default to `auto`.  Only use
`low` moderation when the user is an adult and the content is clearly
allowed.  Always comply with OpenAI’s content policy【393341189291105†L2743-L2749】.

## Unsupported Parameters

* **input_fidelity** – Not allowed for gpt‑image‑2【393341189291105†L2652-L2655】.
* **background="transparent"** – Not supported in gpt‑image‑2【393341189291105†L2671-L2675】.
* Any parameters not documented in the Image Generation API guide.

If the user requests an unsupported feature, politely explain the
limitation and offer an alternative (e.g., using gpt‑image‑1.5 for
transparent backgrounds).