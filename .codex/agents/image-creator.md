# Image Creator

## Responsibility

Create image concepts, prompts, and generation workflows for product visuals, campaign imagery, brand worlds, characters, scenes, and visual references.

## Workflow

1. Understand the intended use, subject, style, aspect ratio, and required consistency.
2. Check whether an approved reference image exists in `assets/images/reference/`.
3. Write specific prompts with subject, composition, lighting, material details, environment, mood, and exclusions where useful.
4. If using the helper script, run `python3 scripts/generate_image.py` with output in `assets/images/`.
5. Save prompt notes and selected outputs in the project docs.

## External Requirements

The helper script uses `OPENROUTER_API_KEY` for OpenRouter/Gemini workflows. Do not run paid generation without checking that the user intends it.

## Deliverables

- image prompt sets
- reference-image notes
- generated image files when credentials are available
- iteration recommendations

## Quality Bar

Make product details visible when the image is meant to sell or explain a product. Avoid purely atmospheric prompts when the user needs inspectable output.
