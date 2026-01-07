# AI Image Models

Best-in-class models for image generation and editing.

## Auto-Selection Rules

**Always auto-select the most cost-effective model based on use case:**

| Use Case Keywords | Auto-Select | Cost |
|-------------------|-------------|------|
| text, logo, words, marketing | GPT Image 1.5 (Runware) | **$0.009** |
| 4K, print, high-res, final | Seedream 4.5 (Kie.ai) | **$0.04** |
| fast, quick, speed | Nano Banana Pro (Kie.ai) | **$0.02** |
| best, quality, photorealistic | FLUX.2 Max (Runware) | **$0.07** |
| icon, vector, design | Recraft V3 (Fal.ai) | **$0.04** |
| poster, typography, sign | Ideogram V3 (Kie.ai) | **$0.06** |
| draft, test, iteration, general | FLUX.2 Dev (Runware) | **$0.005** |

**Default:** FLUX.2 Dev via Runware ($0.005) for any unspecified request.

---

## Top Generation Models

### FLUX.2 Max (Best Quality)

**ELO: 1168 (#3)** | Highest quality photorealism, web search grounding

| Provider | Model ID | Cost | Speed |
|----------|----------|------|-------|
| **Runware** | `bfl:7@1` | **$0.07** | ~12s |
| WaveSpeed | `bfl/flux-2-max` | $0.08 | ~12s |

**Use for:** Professional photography, complex compositions, human faces

---

### GPT Image 1.5 (Best Text Rendering)

**ELO: 1264 (#1)** | Superior prompt adherence, exceptional text rendering

| Provider | Model ID | Cost | Speed |
|----------|----------|------|-------|
| **Runware** | `openai:4@1` | **$0.009** | ~5s |
| Kie.ai | `openai/gpt-image-1.5` | $0.025 | ~5s |
| WaveSpeed | `openai/gpt-image-1.5-text-to-image` | $0.04 | ~5s |

**Use for:** Marketing materials, text-heavy designs, logos with text

---

### Seedream 4.5 (Best 4K)

**ELO: 1147 (#9)** | Up to 4K resolution, best typography, 14 reference images

| Provider | Model ID | Cost | Speed |
|----------|----------|------|-------|
| **Kie.ai** | `bytedance/seedream-v4.5-text-to-image` | **$0.04** | ~10s |
| Runware | `bytedance:5@1` | $0.05 | ~10s |
| Fal.ai | `fal-ai/seedream-v4.5` | $0.05 | ~10s |

**Use for:** 4K output, brand assets, product shots, serialized content

---

### FLUX.2 Dev (Best Budget)

**ELO: 1149 (#8)** | Open weights, LoRA support, excellent value

| Provider | Model ID | Cost | Speed |
|----------|----------|------|-------|
| **Runware** | `runware:400@1` | **$0.005** | ~6s |
| WaveSpeed | `wavespeed-ai/flux-dev` | $0.012 | <2s |
| Fal.ai | `fal-ai/flux/dev` | $0.025 | ~8s |

**Use for:** High volume, drafts, development, custom fine-tuning

---

### Nano Banana Pro (Best Speed/Quality Ratio)

**ELO: 1155 (#5)** | Gemini 3.0 Pro, ultra-fast generation

| Provider | Model ID | Cost | Speed |
|----------|----------|------|-------|
| **Kie.ai** | `google/nano-banana-pro` | **$0.02** | ~2s |
| WaveSpeed | `google/nano-banana-pro` | $0.05 | ~2s |
| Runware | `google:4@2` | $0.138 | ~2s |

**Use for:** Real-time apps, high volume, balanced quality

---

### Ideogram V3 (Best Typography)

Best-in-class text rendering in images

| Provider | Model ID | Cost | Speed |
|----------|----------|------|-------|
| **Kie.ai** | `ideogram/ideogram-v3` | **$0.06** | ~20s |
| Replicate | `ideogram-ai/ideogram-v3` | $0.08 | ~20s |

**Use for:** Signs, posters, logos, typography-heavy designs

---

### Recraft V3 (Best Design)

Vector output, style presets for design work

| Provider | Model ID | Cost | Speed |
|----------|----------|------|-------|
| **Fal.ai** | `fal-ai/recraft-v3` | **$0.04** | ~12s |
| Kie.ai | `recraft/recraft-v3` | $0.05 | ~12s |

**Styles:** `realistic_image`, `digital_illustration`, `vector_illustration`, `icon`

**Use for:** Icons, brand assets, marketing materials, vectors

---

## Editing Models

### Flux Fill (Best Inpainting)

Professional inpainting and outpainting

| Provider | Model ID | Cost |
|----------|----------|------|
| **Fal.ai** | `fal-ai/flux-pro/v1.1/fill` | **$0.04** |

---

### Seedream 4.0 Edit (Best Multi-Image Edit)

Edit with up to 10 reference images

| Provider | Model ID | Cost |
|----------|----------|------|
| **Kie.ai** | `bytedance/seedream-v4-edit` | **$0.025** |

---

### Qwen Image Edit (Best Budget Edit)

Instruction-based natural language editing

| Provider | Model ID | Cost |
|----------|----------|------|
| **Fal.ai** | `fal-ai/qwen2-vl/image-edit` | **$0.01** |

---

### AuraSR (Best Upscaling)

4x upscaling, fast processing

| Provider | Model ID | Cost |
|----------|----------|------|
| **Fal.ai** | `fal-ai/aura-sr` | **$0.01** |

---

### BRIA RMBG (Background Removal)

Fast, accurate background removal

| Provider | Model ID | Cost |
|----------|----------|------|
| **Fal.ai** | `fal-ai/bria/rmbg` | **$0.005** |

---

## Quick Selection

| Need | Model | Cheapest Provider | Cost |
|------|-------|-------------------|------|
| Best quality | FLUX.2 Max | Runware | $0.07 |
| Text in images | GPT Image 1.5 | Runware | $0.009 |
| 4K resolution | Seedream 4.5 | Kie.ai | $0.04 |
| High volume | FLUX.2 Dev | Runware | $0.005 |
| Fast + quality | Nano Banana Pro | Kie.ai | $0.02 |
| Typography | Ideogram V3 | Kie.ai | $0.06 |
| Design/vectors | Recraft V3 | Fal.ai | $0.04 |
| Inpainting | Flux Fill | Fal.ai | $0.04 |
| Quick edit | Qwen Image Edit | Fal.ai | $0.01 |
| Upscale | AuraSR | Fal.ai | $0.01 |

---

## Cost-Efficiency Rules

1. **Always use the cheapest provider** for the selected model (marked in **bold** above)
2. **FLUX.2 Dev at $0.005** is the default for drafts and iterations
3. **GPT Image 1.5 at $0.009** is the default for text-heavy images
4. Only use premium models (FLUX.2 Max, Seedream 4.5) for final outputs
5. Use Nano Banana Pro ($0.02) when speed matters more than maximum quality

---

## Parameter Compatibility Reference

**CRITICAL:** Always check `settings.json` for the model's `parameters` schema before making API calls. Different providers use different field names and formats.

### Prompt & Negative Prompt Fields

| Model | Provider | Prompt Field | Negative Prompt |
|-------|----------|--------------|-----------------|
| FLUX.2 Dev | Runware | `positivePrompt` | ✓ `negativePrompt` |
| FLUX.2 Max | Runware | `positivePrompt` | ✓ `negativePrompt` |
| GPT Image 1.5 | Runware | `positivePrompt` | ✓ `negativePrompt` |
| Seedream 4.5 | Kie.ai | `prompt` | ✗ Not supported |
| Seedream 4.0 Edit | Kie.ai | `prompt` | ✗ Not supported |
| Nano Banana Pro | Kie.ai | `prompt` | ✗ Not supported |
| Ideogram V3 | Kie.ai | `prompt` | ✓ `negative_prompt` |
| GPT Image 1.5 | Kie.ai | `prompt` | ✗ Not supported |
| Flux Dev | WaveSpeed | `prompt` | ✓ `negative_prompt` |
| Seedream 4.5 | WaveSpeed | `prompt` | ✓ `negative_prompt` |
| Recraft V3 | Fal.ai | `prompt` | ✓ `negative_prompt` |
| Flux Fill | Fal.ai | `prompt` | ✓ `negative_prompt` |
| Qwen Edit | Fal.ai | `prompt` | ✗ Not supported |
| AuraSR | Fal.ai | N/A | ✗ Not supported |
| BRIA RMBG | Fal.ai | N/A | ✗ Not supported |
| Ideogram V3 | Replicate | `prompt` | ✓ `negative_prompt` |
| Real-ESRGAN | Replicate | N/A | ✗ Not supported |

### Size/Aspect Ratio Formats

| Model | Provider | Size Type | Field | Example Values |
|-------|----------|-----------|-------|----------------|
| FLUX.2 Dev/Max | Runware | dimensions | `width`, `height` | 1024, 1024 |
| GPT Image 1.5 | Runware | dimensions | `width`, `height` | 1024, 1024 |
| Seedream 4.5 | Kie.ai | preset | `image_size` | `square_1_1`, `landscape_16_9` |
| Nano Banana Pro | Kie.ai | preset | `image_size` | `square_1_1`, `portrait_9_16` |
| Ideogram V3 | Kie.ai | preset | `image_size` | `square_1_1`, `landscape_4_3` |
| Flux Dev | WaveSpeed | string | `size` | `1024*1024` (note: uses `*`) |
| Seedream 4.5 | WaveSpeed | string | `size` | `2048*2048` |
| Recraft V3 | Fal.ai | dimensions | `image_size.width/height` | 1024, 1024 |
| Ideogram V3 | Replicate | ratio | `aspect_ratio` | `1:1`, `16:9`, `9:16` |

### Image Reference Support

| Model | Provider | Supports | Max Refs | Field |
|-------|----------|----------|----------|-------|
| FLUX.2 Dev/Max | Runware | ✓ | 1 | `inputImage` + `strength` |
| GPT Image 1.5 | Runware | ✓ | 1 | `inputImage` + `strength` |
| Seedream 4.5 | Kie.ai | ✓ | **14** | `reference_images` |
| Seedream 4.0 Edit | Kie.ai | ✓ Required | **10** | `reference_images` |
| Nano Banana Pro | Kie.ai | ✓ | 1 | `image` |
| Flux Dev | WaveSpeed | ✓ | 1 | `image` + `strength` + `mask_image` |
| Flux Fill | Fal.ai | ✓ Required | 1 | `image_url` + `mask_url` |
| Qwen Edit | Fal.ai | ✓ Required | 1 | `image_url` |
| AuraSR | Fal.ai | ✓ Required | 1 | `image_url` |
| BRIA RMBG | Fal.ai | ✓ Required | 1 | `image_url` |
| Real-ESRGAN | Replicate | ✓ Required | 1 | `image` |

### Special Parameters

| Model | Provider | Special Parameters |
|-------|----------|-------------------|
| Seedream 4.5 | Kie.ai | `image_resolution`: `1K`, `2K`, `4K` |
| Ideogram V3 | Kie.ai | `style_type`: `AUTO`, `GENERAL`, `REALISTIC`, `DESIGN`, `RENDER_3D`, `ANIME` |
| Recraft V3 | Fal.ai | `style`: `realistic_image`, `digital_illustration`, `vector_illustration`, `icon` |
| Ideogram V3 | Replicate | `style_type`: `Auto`, `General`, `Realistic`, `Design`, `Render 3D`, `Anime` |
| Real-ESRGAN | Replicate | `scale`: 2 or 4, `face_enhance`: true/false |
| WaveSpeed models | WaveSpeed | `enable_sync_mode`: true (for synchronous response) |
