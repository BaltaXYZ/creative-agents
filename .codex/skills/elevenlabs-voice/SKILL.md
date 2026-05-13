---
name: elevenlabs-voice
description: Create ElevenLabs voice profiles, dialogue scripts, and optional generated dialogue audio.
---

# ElevenLabs Voice

Use this skill for voice design, narration, dialogue, podcast scenes, audiobook scenes, ad reads, and character voices.

## Requirements

Optional helper script:

```bash
python3 scripts/generate_dialogue.py --help
```

Environment variable:

```text
ELEVENLABS_API_KEY
```

Python packages:

```bash
python3 -m pip install elevenlabs python-dotenv
```

For long dialogue concatenation, install either `pydub` or `ffmpeg`.

## Voice Profile Format

When creating an ElevenLabs voice style description:

- exactly 300 characters
- English only
- one paragraph
- no line breaks
- include tone, pitch, pace, texture, emotion, accent, and special qualities

## Dialogue JSON

Use this format:

```json
[
  {"text": "First line.", "voice_id": "voice_id_here"},
  {"text": "Second line.", "voice_id": "other_voice_id"}
]
```

Then run:

```bash
python3 scripts/generate_dialogue.py \
  --input docs/projects/example/dialogue.json \
  --output assets/audio/dialogue.mp3
```

## Output Notes

Save voice profiles, scripts, dialogue JSON, pronunciation notes, and generation settings in the project docs. Save generated audio in `assets/audio/`.
