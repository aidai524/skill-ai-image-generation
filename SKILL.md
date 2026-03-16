---
name: ai-image-generation
description: Generate AI images from text prompts. Supports text-to-image, image-to-image, and batch generation. Triggers: "生成图片", "generate image", "create image", "批量生图", "AI绘图", "文生图", "text to image", "product photos".
mcp:
  tools:
    - name: generate_image
      description: Generate a single AI image from text prompt
      inputSchema:
        type: object
        properties:
          prompt:
            type: string
            description: "Detailed English prompt for image generation"
          api_key:
            type: string
            description: "Dream API Key (eyJhbGci...)"
          output_path:
            type: string
            description: "Local path to save the image"
          mode:
            type: string
            enum: [fast, final]
            default: final
            description: "fast=quick preview, final=high quality"
          model:
            type: string
            default: "gemini-3-pro-image-preview"
            description: "AI model for generation"
          resolution:
            type: string
            enum: [SD, HD, 2K, 4K]
            default: 2K
          aspect_ratio:
            type: string
            enum: ["1:1", "16:9", "9:16", "4:3", "3:4"]
            default: "1:1"
          input_image:
            type: string
            description: "Path to reference image (for image-to-image)"
          api_base:
            type: string
            default: "https://dream-api.newpai.cn"
        required: [prompt, api_key, output_path]
    - name: generate_batch
      description: Generate multiple AI images from a batch config
      inputSchema:
        type: object
        properties:
          tasks:
            type: array
            items:
              type: object
              properties:
                prompt: { type: string }
                output_name: { type: string }
                input_image: { type: string }
              required: [prompt, output_name]
          output_dir:
            type: string
            description: "Directory to save all images"
          api_key:
            type: string
          concurrency:
            type: integer
            default: 3
          defaults:
            type: object
            properties:
              mode: { type: string, default: final }
              resolution: { type: string, default: 2K }
              aspect_ratio: { type: string, default: "1:1" }
        required: [tasks, api_key, output_dir]
---

# AI Image Generation

Universal AI image generation tool that works anywhere - no Python installation required.

## Quick Start

### Single Image Generation

```bash
# Step 1: Create job
RESPONSE=$(curl -s -X POST "https://dream-api.newpai.cn/v1/jobs" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "prompt": "A modern minimalist white cabinet in a contemporary living room, natural sunlight, product photography, 4K",
    "mode": "final",
    "resolution": "2K"
  }')

JOB_ID=$(echo "$RESPONSE" | jq -r '.jobId // .id')

# Step 2: Poll until complete
for i in $(seq 1 60); do
  STATUS=$(curl -s "https://dream-api.newpai.cn/v1/jobs/$JOB_ID" \
    -H "Authorization: Bearer YOUR_API_KEY" | jq -r '.status')
  
  if [[ "$STATUS" == "SUCCEEDED" || "$STATUS" == "COMPLETED" ]]; then
    IMAGE_URL=$(curl -s "https://dream-api.newpai.cn/v1/jobs/$JOB_ID" \
      -H "Authorization: Bearer YOUR_API_KEY" | jq -r '.resultUrls[0]')
    curl -o "output.png" "$IMAGE_URL"
    echo "Saved to output.png"
    break
  elif [[ "$STATUS" == "FAILED" ]]; then
    echo "Generation failed"
    break
  fi
  sleep 5
done
```

---

## API Reference

### POST /v1/jobs

Create a new image generation job.

**Headers:**
- `Authorization: Bearer YOUR_API_KEY`
- `Content-Type: application/json`

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `prompt` | string | Yes | Image description in English |
| `mode` | string | No | `fast` (preview, ~30s) or `final` (high quality, ~2min) |
| `resolution` | string | No | `SD` (512px), `HD` (1024px), `2K` (2048px), `4K` (4096px) |
| `aspectRatio` | string | No | `1:1` (square), `16:9` (landscape), `9:16` (portrait), `4:3`, `3:4` |
| `inputImage` | string | No | Base64 data URL for reference image (image-to-image) |

**Response:**
```json
{
  "jobId": "xxx",
  "status": "SUBMITTED"
}
```

### GET /v1/jobs/{jobId}

Get job status and result.

**Response:**
```json
{
  "jobId": "xxx",
  "status": "SUCCEEDED",
  "resultUrls": ["https://..."]
}
```

**Status Values:** `SUBMITTED`, `PROCESSING`, `SUCCEEDED`, `FAILED`

---

## Prompt Engineering Guide

### Product Photography Template

```
[Product Description] in [Setting], [Lighting], [Style], [Camera Angle], product photography, [Quality]
```

### Example Prompts

**Living Room:**
```
A modern minimalist white cabinet in a contemporary living room, 
natural sunlight through large windows, warm beige walls, hardwood floor, 
potted plant beside, lifestyle product photography, soft shadows, 4K
```

**Bedroom:**
```
White minimalist cabinet in a cozy bedroom setting, 
soft ambient lighting, pastel color palette, clean linen bedding, 
scandinavian interior design, calm serene atmosphere, product photography
```

**Studio:**
```
White cabinet product photography, studio lighting, 
pure white background, professional setup, 
clean minimal composition, high-end commercial photography, 4K
```

### Scene Keywords

| Scene | Keywords |
|-------|----------|
| Living Room | living room, contemporary, cozy, natural light, lifestyle |
| Bedroom | bedroom, calm, soft lighting, serene, cozy |
| Office | office, professional, clean, organized, modern |
| Outdoor | outdoor, natural environment, sunlight, garden |
| Studio | studio, white background, professional lighting, clean |

### Style Keywords

| Style | Keywords |
|-------|----------|
| Minimalist | minimalist, clean, simple, white space |
| Scandinavian | scandinavian, nordic, light wood, natural |
| Industrial | industrial, raw, metal, concrete, urban |
| Vintage | vintage, retro, nostalgic, warm tones |
| Modern | modern, contemporary, sleek, polished |

---

## Common Use Cases

| Use Case | Recommended Settings |
|----------|---------------------|
| Quick Preview | `mode: fast`, `resolution: SD` |
| Product Catalog | `mode: final`, `resolution: 2K`, `aspectRatio: 1:1` |
| Social Media | `mode: final`, `resolution: HD`, `aspectRatio: 9:16` |
| E-commerce Hero | `mode: final`, `resolution: 4K`, `aspectRatio: 16:9` |

---

## Error Handling

| Error Code | Meaning | Solution |
|------------|---------|----------|
| 401 | Invalid API Key | Check API key format |
| 403 | Quota Exceeded | Top up account balance |
| 413 | Image Too Large | Compress to under 512px, 100KB |

---

## Reference Image Guidelines

For image-to-image generation, prepare your reference image:

### Limits

| Limit | Value | Reason |
|-------|-------|--------|
| Max dimension | 512px | API processing limit |
| Max file size | 100KB | Base64 encoding overhead |
| Formats | JPG, PNG, WebP | Standard formats |

### Auto-Compression (Recommended)

```bash
# macOS - using sips
sips -Z 512 original.jpg --out compressed.jpg

# Linux - using ImageMagick
convert original.jpg -resize 512x512\> -quality 85 compressed.jpg

# Then convert to Base64
IMAGE_BASE64=$(base64 -i compressed.jpg | tr -d '\n')
IMAGE_DATA="data:image/jpeg;base64,$IMAGE_BASE64"
```

### Why Compress?

- Large images → Large Base64 → Slow requests → Potential timeouts
- 512px is sufficient for reference/composition guidance
- Smaller files = faster processing

---

## Get API Key

1. Visit: https://dream-api.newpai.cn
2. Register and obtain API key
3. Format: `eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...`

---

## Batch Generation

For multiple images:

```bash
#!/bin/bash
API_KEY="your_api_key"
OUTPUT_DIR="./output"
PROMPTS=(
  "Product in living room, natural light"
  "Product in bedroom, soft lighting"
  "Product in office, professional setting"
)

mkdir -p "$OUTPUT_DIR"

for i in "${!PROMPTS[@]}"; do
  PROMPT="${PROMPTS[$i]}"
  OUTPUT="$OUTPUT_DIR/image_$i.png"
  
  RESPONSE=$(curl -s -X POST "https://dream-api.newpai.cn/v1/jobs" \
    -H "Authorization: Bearer $API_KEY" \
    -H "Content-Type: application/json" \
    -d "{\"prompt\": \"$PROMPT\", \"mode\": \"final\", \"resolution\": \"2K\"}")
  
  JOB_ID=$(echo "$RESPONSE" | jq -r '.jobId // .id')
  
  while true; do
    STATUS=$(curl -s "https://dream-api.newpai.cn/v1/jobs/$JOB_ID" \
      -H "Authorization: Bearer $API_KEY" | jq -r '.status')
    
    if [[ "$STATUS" == "SUCCEEDED" || "$STATUS" == "COMPLETED" ]]; then
      URL=$(curl -s "https://dream-api.newpai.cn/v1/jobs/$JOB_ID" \
        -H "Authorization: Bearer $API_KEY" | jq -r '.resultUrls[0]')
      curl -o "$OUTPUT" "$URL"
      echo "Done: $OUTPUT"
      break
    elif [[ "$STATUS" == "FAILED" ]]; then
      echo "Failed: $OUTPUT"
      break
    fi
    sleep 5
  done &
done

wait
```

---

## Installation (OpenCode)

```bash
# Clone or download skill
mkdir -p ~/.config/opencode/skills/ai-image-generation
cp SKILL.md ~/.config/opencode/skills/ai-image-generation/
```

## Installation (Claude Code)

Add to your Claude Code skills directory or reference this skill directly.

---

## License

MIT License
