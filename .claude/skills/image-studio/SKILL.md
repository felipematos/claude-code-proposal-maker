---
name: image-studio
description: "Comprehensive image operations: search stock images (Pexels, Unsplash, Pixabay), generate images with AI (Flux, Seedream, Recraft), and edit images (Qwen, Flux Fill). Use when user invokes /image or asks to find, create, generate, or edit images. Subcommands: search (find stock images), generate (create with AI), edit (modify existing images), setup (configure providers)."
---

# Image Studio

A complete toolkit for image operations: searching stock libraries, generating images with AI, and editing existing images.

## Quick Reference

| Command | Purpose |
|---------|---------|
| `/image setup` | Configure API keys and provider preferences |
| `/image search` | Search stock image providers |
| `/image generate` | Create images with AI models |
| `/image edit` | Modify existing images with AI |

## Workspace Structure

Configuration lives in `{repo-root}/.image-studio/`:

```
.image-studio/
├── settings.json        # Provider and model configuration
├── .env                 # API keys (gitignored)
├── .env.template        # Template for required keys
├── cache/               # Downloaded/generated images cache
└── output/              # Final exported images
```

## Workflow Decision Tree

```
User request
    │
    ├─ "setup" or missing config → Setup Workflow
    ├─ "search" or "find images" → Image Search Workflow
    ├─ "generate" or "create image" → Image Generation Workflow
    └─ "edit" or "modify image" → Image Editing Workflow
```

---

## Setup Workflow

Run when: User invokes `/image setup` OR configuration missing.

1. **Create workspace directory**
   ```
   mkdir -p .image-studio/{cache,output}
   ```

2. **Check for existing .env file**
   - If missing, copy from .env.template
   - Prompt user to edit `.image-studio/.env` with their API keys

3. **Display required API keys based on desired features:**

   | Feature | Required Keys |
   |---------|---------------|
   | Image Search | `PEXELS_API_KEY`, `UNSPLASH_ACCESS_KEY`, `PIXABAY_API_KEY` |
   | Image Generation | `FAL_API_KEY`, `REPLICATE_API_TOKEN`, `RUNWARE_API_KEY` |
   | Image Editing | `FAL_API_KEY`, `REPLICATE_API_TOKEN` |

4. **Ask user which providers to enable:**
   ```
   Which features do you want to configure?
   1. Image Search (Pexels, Unsplash, Pixabay)
   2. Image Generation (Fal.ai, Replicate, Runware)
   3. Image Editing (Fal.ai, Replicate)
   4. All features

   Enter numbers (comma-separated):
   ```

5. **Set default providers in settings.json:**
   - Default search provider
   - Default generation model
   - Default editing model
   - Output preferences (format, quality, naming)

6. **Validate API keys** (optional test calls)

**Example interaction:**
```
User: /image setup
Claude: I'll set up Image Studio. First, I need to create the configuration.

        Please edit `.image-studio/.env` and add your API keys.
        Here's what you'll need based on your usage:

        For image search:
        - PEXELS_API_KEY (free at pexels.com/api)
        - UNSPLASH_ACCESS_KEY (free at unsplash.com/developers)

        For AI generation/editing:
        - FAL_API_KEY (fal.ai)
        - REPLICATE_API_TOKEN (replicate.com)

        Let me know when you've added your keys.
```

---

## Image Search Workflow

Run when: User invokes `/image search` or asks to find/search images.

### Parameters

| Parameter | Description | Default |
|-----------|-------------|---------|
| `query` | Search terms | Required |
| `provider` | pexels, unsplash, pixabay, all | From settings |
| `count` | Number of results | 10 |
| `orientation` | landscape, portrait, square | any |
| `size` | small, medium, large | medium |
| `color` | Filter by dominant color | none |

### Workflow Steps

1. **Parse user request for search parameters**
   ```
   User: Find me 5 landscape photos of mountains at sunset

   Parsed:
   - query: "mountains sunset"
   - count: 5
   - orientation: landscape
   ```

2. **Load settings and API keys**
   - Read `.image-studio/settings.json` for default provider
   - Load API keys from `.image-studio/.env`

3. **Execute search via provider API**

   **Pexels API:**
   ```
   GET https://api.pexels.com/v1/search
   Headers: Authorization: {PEXELS_API_KEY}
   Params: query, per_page, orientation
   ```

   **Unsplash API:**
   ```
   GET https://api.unsplash.com/search/photos
   Headers: Authorization: Client-ID {UNSPLASH_ACCESS_KEY}
   Params: query, per_page, orientation
   ```

   **Pixabay API:**
   ```
   GET https://pixabay.com/api/
   Params: key, q, per_page, orientation, image_type
   ```

4. **Present results to user:**
   ```
   Found 5 images for "mountains sunset":

   1. [Pexels] Mountain Peak at Golden Hour
      - Size: 4000x2667 | Author: John Doe
      - URL: https://images.pexels.com/...
      - License: Free for commercial use

   2. [Pexels] Sunset Over Alpine Lake
      ...

   Which image(s) would you like to download? (numbers, 'all', or 'none')
   ```

5. **Download selected images to cache**
   - Save to `.image-studio/cache/{provider}-{id}.{ext}`
   - Return local file paths

### Provider-Specific Notes

See [providers.md](references/providers.md) for complete API documentation.

---

## Automatic Cost-Effective Model Selection

**CRITICAL:** Always automatically select the most cost-effective model for each use case. Do NOT ask the user which model to use unless they specifically request a different one.

### Use Case → Model Mapping (Auto-Select)

| Use Case | Auto-Select Model | Provider | Cost |
|----------|-------------------|----------|------|
| Drafts, iterations, testing | FLUX.2 Dev | Runware | **$0.005** |
| Text, logos, marketing | GPT Image 1.5 | Runware | **$0.009** |
| Fast generation, balanced | Nano Banana Pro | Kie.ai | **$0.02** |
| 4K, high-resolution, final | Seedream 4.5 | Kie.ai | **$0.04** |
| Typography, signs, posters | Ideogram V3 | Kie.ai | **$0.06** |
| Icons, vectors, design | Recraft V3 | Fal.ai | **$0.04** |
| Maximum quality, photorealism | FLUX.2 Max | Runware | **$0.07** |
| Inpainting/outpainting | Flux Fill | Fal.ai | **$0.04** |
| Quick edits | Qwen Image Edit | Fal.ai | **$0.01** |
| Upscaling | AuraSR | Fal.ai | **$0.01** |
| Background removal | BRIA RMBG | Fal.ai | **$0.005** |

### Selection Logic

When user requests image generation:

1. **Analyze the request** to determine use case:
   - Contains text/words/logo → GPT Image 1.5
   - Mentions "quick", "draft", "test" → FLUX.2 Dev
   - Mentions "4K", "high-res", "print" → Seedream 4.5
   - Mentions "fast", "speed" → Nano Banana Pro
   - Mentions "best quality", "photorealistic" → FLUX.2 Max
   - Mentions "icon", "vector", "design" → Recraft V3
   - Mentions "sign", "poster", "typography" → Ideogram V3
   - Default/general requests → FLUX.2 Dev ($0.005)

2. **Route to cheapest provider** for that model (see table above)

3. **Fall back** if provider unavailable:
   - FLUX.2 Dev: Runware → WaveSpeed → Fal.ai
   - GPT Image 1.5: Runware → Kie.ai
   - Seedream 4.5: Kie.ai → Runware → Fal.ai
   - Nano Banana Pro: Kie.ai → WaveSpeed

### Example Behavior

```
User: "Generate a logo for my coffee shop"
→ Detected: text/logo use case
→ Auto-select: GPT Image 1.5 via Runware ($0.009)

User: "Create a landscape photo"  
→ Detected: general image
→ Auto-select: FLUX.2 Dev via Runware ($0.005)

User: "I need a 4K product shot for print"
→ Detected: 4K/print use case
→ Auto-select: Seedream 4.5 via Kie.ai ($0.04)

User: "Make me a quick draft of a robot"
→ Detected: draft/quick
→ Auto-select: FLUX.2 Dev via Runware ($0.005)
```

---

## Image Generation Workflow

Run when: User invokes `/image generate` or asks to create/generate an image.

### Parameters

| Parameter | Description | Default |
|-----------|-------------|---------|
| `prompt` | Image description | Required |
| `model` | AI model to use | From settings |
| `size` | Output dimensions | 1024x1024 |
| `style` | Style preset (if supported) | none |
| `negative_prompt` | What to avoid | none |
| `count` | Number of variations | 1 |

### Parameter Resolution (CRITICAL)

Before making any API call, you MUST check the model's `parameters` schema in settings.json to use the correct field names and formats. Different providers use different parameter names and formats.

**Step 1: Get model parameters from settings.json**
```
model.parameters = {
  prompt_field: "positivePrompt" | "prompt",
  negative_prompt: { supported: bool, field: string },
  size: { type: "dimensions" | "preset" | "string" | "fixed" | "ratio", ... },
  count_field: "numberResults" | "num_images" | "max_images" | "n",
  ...
}
```

**Step 2: Map user input to provider-specific fields**

| User Input | Check | Use Field |
|------------|-------|-----------|
| Prompt | `parameters.prompt_field` | The specified field name |
| Negative prompt | `parameters.negative_prompt.supported` | If true, use `.field` name; if false, OMIT |
| Size | `parameters.size.type` | Format based on type (see below) |
| Count | `parameters.count_field` | The specified field name |
| Image reference | `parameters.image_input.supported` | If true, use `.field` name |

**Step 3: Format size correctly by type**

| Size Type | Format | Example |
|-----------|--------|---------|
| `dimensions` | Use `width_field` and `height_field` separately | `width: 1024, height: 768` |
| `preset` | Use predefined values from `values` array | `image_size: "landscape_16_9"` |
| `string` | Single string with format from `format` | `size: "1024*1024"` |
| `fixed` | Must use exact value from `values` array | `size: "1024x1024"` |
| `ratio` | Aspect ratio string | `aspectRatio: "16:9"` |

**Step 4: Only include supported parameters**
- Do NOT send `negative_prompt` if `parameters.negative_prompt.supported` is false
- Do NOT send `style` unless `parameters.style` exists
- Do NOT send image references unless `parameters.image_input.supported` is true

### Workflow Steps

1. **Parse user request**
   ```
   User: Generate a cyberpunk cityscape at night, neon lights, rain

   Parsed:
   - prompt: "cyberpunk cityscape at night, neon lights, rain"
   - model: (from settings or ask)
   - size: 1024x1024
   ```

2. **Auto-select model based on use case analysis**

   Analyze the user's prompt and automatically select the most cost-effective model:

   | Detected Keywords | Model | Cost |
   |-------------------|-------|------|
   | text, logo, words, sign | GPT Image 1.5 (Runware) | $0.009 |
   | 4K, print, high-res, final | Seedream 4.5 (Kie.ai) | $0.04 |
   | fast, quick, speed | Nano Banana Pro (Kie.ai) | $0.02 |
   | best, quality, photorealistic | FLUX.2 Max (Runware) | $0.07 |
   | icon, vector, design | Recraft V3 (Fal.ai) | $0.04 |
   | poster, typography, sign | Ideogram V3 (Kie.ai) | $0.06 |
   | draft, test, iteration | FLUX.2 Dev (Runware) | $0.005 |
   | (default/general) | FLUX.2 Dev (Runware) | $0.005 |

   **Do NOT ask user which model** unless they explicitly request options.
   Just proceed with the cost-effective selection and inform them:

   ```
   Generating with [Model Name] ($X.XX) - best for [use case]...
   ```

3. **Enhance prompt if requested**
   - Add style modifiers
   - Add quality boosters: "highly detailed, 8k, professional"
   - Apply model-specific optimizations

4. **Submit generation request**

   **Fal.ai Models:**
   ```
   POST https://fal.run/{model-id}
   Headers: Authorization: Key {FAL_API_KEY}
   Body: {
     prompt, image_size, num_images,
     negative_prompt, guidance_scale
   }
   ```

   **Replicate Models:**
   ```
   POST https://api.replicate.com/v1/predictions
   Headers: Authorization: Bearer {REPLICATE_API_TOKEN}
   Body: {
     version: "{model-version}",
     input: { prompt, width, height, ... }
   }
   ```

   **Runware Models:**
   ```
   POST https://api.runware.ai/v1/images/generations
   Headers: Authorization: Bearer {RUNWARE_API_KEY}
   Body: {
     positivePrompt, model, width, height, numberResults
   }
   ```

   **Kie.ai Models (Async):**
   ```
   POST https://api.kie.ai/api/v1/jobs/createTask
   Headers: Authorization: Bearer {KIE_API_KEY}
   Body: {
     model: "{model-id}",
     prompt, image_size, image_resolution, max_images
   }
   Response: { task_id } -> Poll /jobs/queryTaskInfo or use callback
   ```

   **WaveSpeed Models (Async):**
   ```
   POST https://api.wavespeed.ai/api/v3/{model-id}
   Headers: Authorization: Bearer {WAVESPEED_API_KEY}
   Body: {
     prompt, size, num_images, seed, guidance_scale,
     enable_sync_mode: true (for synchronous)
   }
   ```

   **OpenAI Models:**
   ```
   POST https://api.openai.com/v1/images/generations
   Headers: Authorization: Bearer {OPENAI_API_KEY}
   Body: {
     model: "dall-e-3",
     prompt, size, quality, n
   }
   ```

   **Google Imagen Models:**
   ```
   POST https://generativelanguage.googleapis.com/v1beta/models/{model}:generateImages
   Headers: x-goog-api-key: {GOOGLE_API_KEY}
   Body: {
     prompt, numberOfImages, aspectRatio
   }
   ```

5. **Poll for completion** (async APIs)
   - Check status every 2-5 seconds
   - Show progress indicator

6. **Download and save result**
   - Save to `.image-studio/output/{timestamp}-{model}.{ext}`
   - Display image path and preview info

### Model Selection Guide

See [models.md](references/models.md) for complete model documentation.

**Quick recommendations (cheapest provider shown):**
- **Best value:** FLUX.2 Dev via Runware ($0.005)
- **Text in images:** GPT Image 1.5 via Runware ($0.009)
- **Fast + quality:** Nano Banana Pro via Kie.ai ($0.02)
- **4K resolution:** Seedream 4.5 via Kie.ai ($0.04)
- **Maximum quality:** FLUX.2 Max via Runware ($0.07)
- **Typography:** Ideogram V3 via Kie.ai ($0.06)
- **Design/vectors:** Recraft V3 via Fal.ai ($0.04)

---

## Image Editing Workflow

Run when: User invokes `/image edit` or asks to modify/edit an image.

### Supported Operations

| Operation | Description | Models |
|-----------|-------------|--------|
| `inpaint` | Fill masked areas | Flux Fill, Qwen2.5 Omni |
| `outpaint` | Extend image boundaries | Flux Fill |
| `remove` | Remove objects | Flux Fill, Bria RMBG |
| `upscale` | Increase resolution | Real-ESRGAN, AuraSR |
| `style` | Apply style transfer | Flux Redux |
| `instruct` | Edit by description | Qwen Image Edit |

### Workflow Steps

1. **Get source image**
   ```
   User: Edit this image to remove the person in the background

   Claude: Please provide the image:
   1. Path to local file
   2. URL to download
   3. Use last generated/downloaded image
   ```

2. **Determine operation type**
   - Analyze user request
   - Suggest appropriate operation and model

3. **Collect operation-specific parameters**

   **For inpainting:**
   - Mask image or description of area to edit
   - Prompt for replacement content

   **For upscaling:**
   - Scale factor (2x, 4x)
   - Enhancement options (denoise, sharpen)

   **For instruction-based editing:**
   - Edit instruction in natural language

4. **Execute edit via appropriate API**

   **Qwen2.5 Omni Edit (Fal.ai):**
   ```
   POST https://fal.run/fal-ai/qwen2-vl/image-edit
   Body: {
     image_url, prompt (edit instruction)
   }
   ```

   **Flux Fill (Fal.ai):**
   ```
   POST https://fal.run/fal-ai/flux-pro/v1.1/fill
   Body: {
     image_url, mask_url, prompt
   }
   ```

   **Real-ESRGAN Upscale (Replicate):**
   ```
   POST https://api.replicate.com/v1/predictions
   Body: {
     version: "real-esrgan",
     input: { image, scale }
   }
   ```

5. **Save result and show comparison**
   - Save to `.image-studio/output/edit-{timestamp}.{ext}`
   - Display before/after comparison info

---

## Environment Variables

Create `.image-studio/.env` with your API keys:

```bash
# Image Search Providers (Free)
PEXELS_API_KEY=your_pexels_key
UNSPLASH_ACCESS_KEY=your_unsplash_key
PIXABAY_API_KEY=your_pixabay_key

# AI Generation & Editing - Primary Providers
FAL_API_KEY=your_fal_key
REPLICATE_API_TOKEN=your_replicate_token

# AI Generation - Alternative Providers
RUNWARE_API_KEY=your_runware_key
KIE_API_KEY=your_kie_key
WAVESPEED_API_KEY=your_wavespeed_key

# Direct Provider APIs
OPENAI_API_KEY=your_openai_key
GOOGLE_API_KEY=your_google_key
```

**Getting API Keys:**

| Provider | URL | Cost |
|----------|-----|------|
| Pexels | https://www.pexels.com/api/ | Free |
| Unsplash | https://unsplash.com/developers | Free |
| Pixabay | https://pixabay.com/api/docs/ | Free |
| Fal.ai | https://fal.ai | Pay-per-use |
| Replicate | https://replicate.com | Pay-per-use |
| Runware | https://runware.ai | Pay-per-use |
| Kie.ai | https://kie.ai/api-key | Pay-per-use |
| WaveSpeed | https://wavespeed.ai/accesskey | Pay-per-use |
| OpenAI | https://platform.openai.com/api-keys | Pay-per-use |
| Google | https://aistudio.google.com/apikey | Pay-per-use |

---

## Settings Configuration

The `settings.json` file controls default behaviors:

```json
{
  "search": {
    "default_provider": "pexels",
    "default_count": 10,
    "preferred_orientation": "landscape",
    "auto_download": false
  },
  "generation": {
    "default_model": "fal-ai/flux/schnell",
    "default_size": "1024x1024",
    "enhance_prompts": true,
    "save_metadata": true
  },
  "editing": {
    "default_model": "fal-ai/flux-pro/v1.1/fill",
    "auto_backup": true
  },
  "output": {
    "format": "png",
    "quality": 95,
    "naming": "{operation}-{timestamp}"
  }
}
```

---

## Resources

### references/

- [providers.md](references/providers.md) - Image search provider documentation
- [models.md](references/models.md) - AI model specifications and recommendations
