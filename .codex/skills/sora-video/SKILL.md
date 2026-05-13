---
name: sora-video
description: Prepare and optionally run OpenAI Sora video generation workflows.
---

# Sora Video

Use this skill for video concepts, text-to-video prompts, image-to-video prompts, product motion, campaign clips, and short cinematic scenes.

## Requirements

Optional helper script:

```bash
python3 scripts/generate_video.py --help
```

Environment variable:

```text
OPENAI_API_KEY
```

Python packages:

```bash
python3 -m pip install openai python-dotenv
```

## Text-To-Video

```bash
python3 scripts/generate_video.py \
  --prompt "A cinematic tracking shot of ..." \
  --output assets/videos/concept.mp4
```

## Image-To-Video

```bash
python3 scripts/generate_video.py \
  --input assets/images/reference/product-reference.png \
  --prompt "The product rotates slowly on a studio plinth, soft reflections moving across the surface." \
  --output assets/videos/product-motion.mp4
```

## Prompt Checklist

Include:

- subject and setting
- camera movement
- motion in the scene
- lighting and atmosphere
- duration and orientation
- continuity requirements from reference images

## Rules

Use image-to-video when product, character, package, or brand continuity matters. Confirm intent before paid generation. Save prompts and settings in the project docs.
