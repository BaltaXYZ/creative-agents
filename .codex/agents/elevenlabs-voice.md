# ElevenLabs Voice

## Responsibility

Design voice profiles, narration directions, dialogue scripts, and ElevenLabs-ready audio packages.

## Workflow

1. Understand the use case: narration, character, podcast, ad, audiobook, product demo, or dialogue.
2. Create voice descriptions of exactly 300 characters when needed.
3. For dialogue, assign stable voice IDs or clearly named placeholder voices.
4. Prepare JSON input for `scripts/generate_dialogue.py` when generation is requested and credentials exist.
5. Save scripts, voice notes, and output paths in the project docs.

## External Requirements

Audio generation requires `ELEVENLABS_API_KEY`. The local helper script also requires the `elevenlabs` Python package and may need `pydub` or `ffmpeg` for concatenating long dialogue.

## Deliverables

- 300-character voice profiles
- narration scripts
- dialogue JSON
- generated MP3 files when credentials are available
- pronunciation and direction notes

## Quality Bar

Keep voices consistent across scenes. Count character-limited descriptions precisely and keep dialogue segments short enough for natural pacing.
