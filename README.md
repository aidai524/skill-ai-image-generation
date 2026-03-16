# AI Image Generation Skill

Generate AI images from text prompts. Works everywhere - no Python required.

## Features

- Text-to-Image generation
- Image-to-Image (reference image) support
- Batch generation
- High-quality prompts engineering guide
- Universal: works with curl/fetch (no dependencies)

## Installation

### OpenCode

```bash
mkdir -p ~/.config/opencode/skills/ai-image-generation
curl -o ~/.config/opencode/skills/ai-image-generation/SKILL.md \
  https://raw.githubusercontent.com/your-repo/skill-ai-image-generation/main/SKILL.md
```

Or clone:

```bash
git clone https://github.com/your-repo/skill-ai-image-generation.git
cp skill-ai-image-generation/SKILL.md ~/.config/opencode/skills/ai-image-generation/
```

### Claude Code

Add to your Claude Code configuration:

```json
{
  "skills": [
    {
      "name": "ai-image-generation",
      "path": "/path/to/skill-ai-image-generation/SKILL.md"
    }
  ]
}
```

## Usage

Simply ask AI to generate an image:

```
Generate a product photo of a white minimalist cabinet in a living room
```

```
生成5张不同场景的柜子产品图
```

## API Key

Get your API key from: https://dream-api.newpai.cn

The AI will ask for your API key when needed, or you can provide it in the request.

## Examples

### Single Image

```
Generate an image: "A modern white cabinet in a scandinavian living room, natural light, product photography"
API Key: eyJhbGci...
Save to: ~/Downloads/cabinet.png
```

### Batch Generation

```
Generate 3 product photos for a white cabinet:
1. Living room scene
2. Bedroom scene  
3. Studio white background

API Key: eyJhbGci...
Output directory: ~/Downloads/cabinet-photos
```

## MCP Tools

This skill exposes two MCP tools:

### generate_image

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| prompt | string | Yes | Image description |
| api_key | string | Yes | Dream API key |
| output_path | string | Yes | Save location |
| mode | string | No | `fast` or `final` |
| resolution | string | No | SD, HD, 2K, 4K |
| aspect_ratio | string | No | 1:1, 16:9, 9:16, etc. |
| input_image | string | No | Reference image path |

### generate_batch

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| tasks | array | Yes | List of {prompt, output_name} |
| api_key | string | Yes | Dream API key |
| output_dir | string | Yes | Output directory |
| concurrency | int | No | Parallel jobs (default: 3) |

## Prompt Engineering

The skill includes a comprehensive prompt engineering guide:

- Product photography templates
- Scene keywords (living room, bedroom, studio, etc.)
- Style keywords (minimalist, scandinavian, industrial, etc.)
- Common use case presets

## Troubleshooting

| Error | Solution |
|-------|----------|
| 401 Invalid API Key | Check key format |
| 403 Quota Exceeded | Top up balance |
| 413 Image Too Large | Compress to <10MB |

## License

MIT License - Free to use and distribute.

## Contributing

Issues and pull requests welcome!

## Support

- Documentation: See SKILL.md
- API Provider: https://dream-api.newpai.cn
