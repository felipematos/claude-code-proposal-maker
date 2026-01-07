# AI Image Generation Providers

Complete documentation for AI image generation providers.

---

## Provider Overview

| Provider | Base URL | Auth Method | Async | Best For |
|----------|----------|-------------|-------|----------|
| Fal.ai | https://fal.run | Key header | Yes | Flux models, editing |
| Replicate | https://api.replicate.com/v1 | Bearer token | Yes | Variety, open models |
| Runware | https://api.runware.ai/v1 | Bearer token | No | Budget, 400k+ models |
| Kie.ai | https://api.kie.ai/api/v1 | Bearer token | Yes | Seedream, GPT Image |
| WaveSpeed | https://api.wavespeed.ai/api/v3 | Bearer token | Yes | Speed, Flux variants |
| OpenAI | https://api.openai.com/v1 | Bearer token | No | DALL-E, GPT Image |
| Google | https://generativelanguage.googleapis.com | API key header | No | Imagen, Gemini |

---

## Runware

**Website:** https://runware.ai
**API Docs:** https://runware.ai/docs/en/image-inference/api-reference
**Pricing:** https://runware.ai/pricing

### Getting API Key

1. Create account at https://runware.ai
2. Navigate to API Keys section
3. Generate new key
4. New users receive $10 free credits

### API Reference

**Base URL:** `https://api.runware.ai/v1`

**Authentication:**
```
Authorization: Bearer {RUNWARE_API_KEY}
Content-Type: application/json
```

**Generate Image:**
```http
POST /images/generations
Body: {
  "positivePrompt": "A beautiful landscape",
  "model": "runware:400@1",
  "width": 1024,
  "height": 1024,
  "numberResults": 1,
  "steps": 28,
  "CFGScale": 7.5,
  "seed": -1
}
```

**Response:**
```json
{
  "data": [{
    "imageUUID": "uuid",
    "imageURL": "https://...",
    "seed": 12345
  }]
}
```

### Available Models

| Model | ID | Cost/Image | Best For |
|-------|-----|------------|----------|
| FLUX.2 Dev | `runware:400@1` | $0.005 | Budget, developers |
| FLUX.2 Flex | `bfl:6@1` | $0.06 | Text placement |
| FLUX.2 Max | `bfl:7@1` | $0.07 | Highest quality |
| GPT Image 1.5 | `openai:4@1` | $0.009 | Text rendering |
| Nano Banana Pro | `google:4@2` | $0.138 | Gemini quality |
| Seedream 4.5 | `bytedance:5@1` | ~$0.05 | 4K, multi-ref |
| P-Image | `pruna:1@1` | ~$0.002 | Real-time |
| Kling O1 | `kling:1@1` | ~$0.05 | Characters |

### Model ID System (AIR)

Runware uses AIR (AI Resource) identifiers: `provider:model@version`
- `runware:400@1` - Runware's optimized Flux
- `bfl:6@1` - Black Forest Labs model
- `openai:4@1` - OpenAI model via Runware

---

## Kie.ai

**Website:** https://kie.ai
**API Docs:** https://docs.kie.ai/
**Pricing:** https://kie.ai/pricing (Credit-based, 1 credit ≈ $0.005)

### Getting API Key

1. Create account at https://kie.ai
2. Go to https://kie.ai/api-key
3. Generate API key
4. Minimum purchase: $5

### API Reference

**Base URL:** `https://api.kie.ai/api/v1`

**Authentication:**
```
Authorization: Bearer {KIE_API_KEY}
Content-Type: application/json
```

**Create Task (Async):**
```http
POST /jobs/createTask
Body: {
  "model": "bytedance/seedream-v4-text-to-image",
  "prompt": "A beautiful landscape",
  "image_size": "landscape_16_9",
  "image_resolution": "2K",
  "max_images": 1,
  "seed": -1,
  "callback_url": "https://your-webhook.com/callback"
}
```

**Response:**
```json
{
  "code": 200,
  "data": {
    "task_id": "abc123"
  }
}
```

**Query Task:**
```http
GET /jobs/queryTaskInfo?task_id=abc123
```

**Response:**
```json
{
  "code": 200,
  "data": {
    "status": "completed",
    "progress": 100,
    "output": {
      "images": ["https://..."]
    }
  }
}
```

### Available Models

| Model | ID | Cost | Best For |
|-------|-----|------|----------|
| Seedream 4.0 | `bytedance/seedream-v4-text-to-image` | 5 credits (~$0.025) | Fast 4K |
| Seedream 4.0 Edit | `bytedance/seedream-v4-edit` | 5 credits | Multi-image edit |
| Seedream 4.5 | `bytedance/seedream-v4.5-text-to-image` | ~8 credits | Enhanced realism |
| GPT Image 1 | `openai/gpt-image-1` | 6 credits (~$0.03) | Text rendering |
| GPT Image 1.5 | `openai/gpt-image-1.5` | ~5 credits | Fast + text |
| Flux 2 Pro | `blackforestlabs/flux-2-pro` | ~10 credits | High quality |
| Ideogram V3 | `ideogram/ideogram-v3` | ~8 credits | Text in images |
| Recraft V3 | `recraft/recraft-v3` | ~8 credits | Design, vectors |
| Nano Banana Pro | `google/nano-banana-pro` | 4 credits (~$0.02) | Budget Gemini |

### Rate Limits

- 20 requests per 10 seconds (account-level)
- Files stored for 14 days
- Logs stored for 2 months

---

## WaveSpeed

**Website:** https://wavespeed.ai
**API Docs:** https://wavespeed.ai/docs/docs
**API Keys:** https://wavespeed.ai/accesskey

### Getting API Key

1. Create account at https://wavespeed.ai
2. Go to API Keys in dashboard
3. Generate new key
4. Store securely (shown once)

### API Reference

**Base URL:** `https://api.wavespeed.ai/api/v3`

**Authentication:**
```
Authorization: Bearer {WAVESPEED_API_KEY}
Content-Type: application/json
```

**Generate Image:**
```http
POST /{model-id}
Example: POST /wavespeed-ai/flux-dev
Body: {
  "prompt": "A beautiful landscape",
  "size": "1024*1024",
  "num_inference_steps": 28,
  "seed": -1,
  "guidance_scale": 3.5,
  "num_images": 1,
  "output_format": "jpeg",
  "enable_sync_mode": true
}
```

**Response (Sync Mode):**
```json
{
  "code": 200,
  "message": "success",
  "data": {
    "id": "task_id",
    "model": "flux-dev",
    "outputs": ["https://..."],
    "status": "completed",
    "timings": {
      "inference": 1850
    }
  }
}
```

**Async Mode:**
Set `enable_sync_mode: false`, then poll:
```http
GET /predictions/{task_id}
```

### Available Models

| Model | Endpoint | Cost | Speed |
|-------|----------|------|-------|
| Flux Dev | `wavespeed-ai/flux-dev` | $0.012 | <2s |
| Flux Schnell | `wavespeed-ai/flux-schnell` | ~$0.008 | <1s |
| Flux Dev LoRA | `wavespeed-ai/flux-dev-lora` | $0.015 | ~2s |
| Z-Image Turbo | `wavespeed-ai/z-image-turbo` | ~$0.005 | <1s |
| Seedream V3.1 | `bytedance/seedream-v3.1` | ~$0.03 | ~3s |
| Seedream V4 | `bytedance/seedream-v4` | ~$0.04 | ~4s |
| Qwen Image | `wavespeed-ai/qwen-image` | $0.025 | ~3s |
| GPT Image 1.5 | `openai/gpt-image-1.5-text-to-image` | ~$0.04 | ~3s |
| DALL-E 3 | `openai/dall-e-3` | ~$0.08 | ~5s |
| Imagen 4 | `google/imagen-4` | ~$0.05 | ~4s |

### Image-to-Image Support

For models supporting img2img (flux-dev, etc.):
```json
{
  "prompt": "Make it sunset",
  "image": "https://... or base64",
  "strength": 0.8,
  "mask_image": "https://... (for inpainting)"
}
```

---

## OpenAI (Direct)

**Website:** https://platform.openai.com
**API Docs:** https://platform.openai.com/docs/guides/images
**Pricing:** https://openai.com/api/pricing/

### Getting API Key

1. Create account at https://platform.openai.com
2. Go to API Keys
3. Create new secret key
4. Add billing information

### API Reference

**Base URL:** `https://api.openai.com/v1`

**Authentication:**
```
Authorization: Bearer {OPENAI_API_KEY}
Content-Type: application/json
```

**Generate Image (DALL-E 3):**
```http
POST /images/generations
Body: {
  "model": "dall-e-3",
  "prompt": "A beautiful landscape",
  "n": 1,
  "size": "1024x1024",
  "quality": "standard",
  "response_format": "url"
}
```

**Response:**
```json
{
  "created": 1234567890,
  "data": [{
    "url": "https://...",
    "revised_prompt": "..."
  }]
}
```

### Available Models

| Model | Sizes | Cost | Features |
|-------|-------|------|----------|
| dall-e-3 | 1024x1024, 1024x1792, 1792x1024 | $0.04-0.12 | Best quality |
| dall-e-2 | 256x256, 512x512, 1024x1024 | $0.016-0.02 | Edit, variations |
| gpt-image-1 | 1024x1024 | ~$0.03 | ChatGPT native |

### Quality Settings (DALL-E 3)

- `standard`: Default quality
- `hd`: Higher detail, 2x cost

---

## Google (Direct)

**Website:** https://ai.google.dev
**API Docs:** https://ai.google.dev/gemini-api/docs/imagen
**Pricing:** https://ai.google.dev/pricing

### Getting API Key

1. Go to https://aistudio.google.com/apikey
2. Create API key
3. Enable Generative Language API

### API Reference

**Base URL:** `https://generativelanguage.googleapis.com/v1beta`

**Authentication:**
```
x-goog-api-key: {GOOGLE_API_KEY}
Content-Type: application/json
```

**Generate Image (Imagen):**
```http
POST /models/imagen-3.0-generate-002:generateImages
Body: {
  "prompt": "A beautiful landscape",
  "numberOfImages": 1,
  "aspectRatio": "1:1",
  "safetyFilterLevel": "block_only_high"
}
```

**Response:**
```json
{
  "images": [{
    "bytesBase64Encoded": "...",
    "mimeType": "image/png"
  }]
}
```

### Available Models

| Model | ID | Features |
|-------|-----|----------|
| Imagen 3 | `imagen-3.0-generate-002` | High quality |
| Imagen 4 | `imagen-4.0-generate-preview-05-20` | Latest, enhanced |
| Gemini Image | `gemini-3.0-pro-image` | Nano Banana Pro |

---

## Provider Comparison

### By Cost (Low to High)

1. **Runware FLUX.2 Dev** - $0.005/image
2. **Runware P-Image** - ~$0.002/image
3. **WaveSpeed Z-Image Turbo** - ~$0.005/image
4. **Runware GPT Image 1.5** - $0.009/image
5. **WaveSpeed Flux Dev** - $0.012/image
6. **Kie Nano Banana Pro** - $0.02/image
7. **Kie Seedream 4.0** - $0.025/image
8. **Kie GPT Image 1** - $0.03/image

### By Quality

1. **FLUX.2 Max** (Runware) - Web search grounding
2. **Seedream 4.5** (Multiple) - 4K, multi-reference
3. **Flux 1.1 Pro Ultra** (Fal.ai) - Best Flux quality
4. **DALL-E 3** (OpenAI) - Creative understanding
5. **Imagen 4** (Google) - Latest Google quality

### By Speed

1. **P-Image** (Runware) - Sub-second
2. **Z-Image Turbo** (WaveSpeed) - Sub-second
3. **Flux Schnell** (Multiple) - ~1-2 seconds
4. **Seedream 4.0** (Kie) - 2K in <1.8s
5. **Flux Dev** (WaveSpeed) - <2 seconds

### By Text Rendering

1. **Ideogram V3** - Best overall
2. **GPT Image 1.5** - Excellent
3. **FLUX.2 Flex** - Precise placement
4. **Recraft V3** - Design text

---

## Implementation Notes

### Async vs Sync

**Sync providers** (immediate response):
- Runware, OpenAI, Google

**Async providers** (polling/webhook required):
- Kie.ai, WaveSpeed (optional sync mode), Fal.ai, Replicate

### Webhook Pattern (Kie.ai)

```python
# Submit task with callback
response = requests.post(
    "https://api.kie.ai/api/v1/jobs/createTask",
    headers={"Authorization": f"Bearer {api_key}"},
    json={
        "model": "bytedance/seedream-v4-text-to-image",
        "prompt": prompt,
        "callback_url": "https://your-server.com/webhook"
    }
)
task_id = response.json()["data"]["task_id"]

# Your webhook receives:
# POST /webhook
# Body: { "task_id": "...", "status": "completed", "output": {...} }
```

### Polling Pattern

```python
import time

def poll_for_result(provider_url, task_id, headers, max_wait=120):
    start = time.time()
    while time.time() - start < max_wait:
        response = requests.get(
            f"{provider_url}/status/{task_id}",
            headers=headers
        )
        data = response.json()
        if data["status"] == "completed":
            return data["output"]
        elif data["status"] == "failed":
            raise Exception(data.get("error"))
        time.sleep(2)
    raise TimeoutError("Generation timed out")
```

### Error Handling

Common error codes across providers:
- 401: Invalid API key
- 403: Insufficient credits / Rate limit
- 400: Invalid parameters
- 500: Server error (retry with backoff)

```python
import time

def generate_with_retry(generate_func, max_retries=3):
    for attempt in range(max_retries):
        try:
            return generate_func()
        except Exception as e:
            if "rate limit" in str(e).lower():
                wait_time = 2 ** attempt
                time.sleep(wait_time)
            else:
                raise
    raise Exception("Max retries exceeded")
```
