---
name: image-generation
description: Prepare and optionally run image generation workflows for creative product projects.
---

# Image Generation

Use this skill for product images, campaign visuals, concept art, reference images, style exploration, and image-to-image transformations.

## Requirements

Optional helper script:

```bash
python3 scripts/generate_image.py --help
```

Environment variable:

```text
OPENROUTER_API_KEY
```

Python packages:

```bash
python3 -m pip install openai python-dotenv
```

## Text-To-Image

```bash
python3 scripts/generate_image.py \
  --prompt "A studio product photograph of ..." \
  --output assets/images/product-concept.png
```

## Image-To-Image

```bash
python3 scripts/generate_image.py \
  --input assets/images/reference/product-reference.png \
  --prompt "Create a matching campaign image with ..." \
  --output assets/images/campaign-variant.png
```

## Prompt Checklist

Include:

- subject and product details
- composition and camera angle
- lighting
- material and texture
- background or environment
- mood and color direction
- aspect ratio or framing needs

## Output Notes

Save generated image files in `assets/images/`. Save prompts, generation settings, selected outputs, and rejected directions in the current project docs.
