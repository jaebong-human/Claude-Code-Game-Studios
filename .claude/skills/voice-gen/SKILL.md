---
name: voice-gen
description: Use when generating voice audio from dialogue — browse voices, generate speech from text or dialogue files, and tune output with emotion, pitch, tempo controls via Typecast TTS.
argument-hint: "[character name, scene file path, or free text]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Bash, AskUserQuestion
---

# Voice Gen — Typecast TTS

Generate voice audio from text or dialogue files using the Typecast TTS API.

**Setup:** Set `TYPECAST_API_KEY` environment variable. Base URL: `https://api.typecast.ai`

---

## Quick: Generate Speech from Text

```bash
curl -s -X POST \
  -H "X-API-Key: $TYPECAST_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "text": "Hello, welcome to the tavern.",
    "voice_id": "tc_YOUR_VOICE_ID",
    "model": "ssfm-v30",
    "format": "mp3",
    "emotion_preset": "normal"
  }' \
  https://api.typecast.ai/v1/text-to-speech \
  -o output.mp3
```

Response is raw audio binary — always pipe to `-o`.

---

## Browse Voices

```bash
# List all voices
curl -s -H "X-API-Key: $TYPECAST_API_KEY" https://api.typecast.ai/v2/voices

# Filter by gender / use case
curl -s -H "X-API-Key: $TYPECAST_API_KEY" https://api.typecast.ai/v2/voices | \
  python3 -c "
import json, sys
voices = json.load(sys.stdin)
for v in voices:
    print(v['voice_id'], v['voice_name'], v['gender'], v.get('use_cases', []))
"

# Inspect a specific voice (check supported emotions)
curl -s -H "X-API-Key: $TYPECAST_API_KEY" https://api.typecast.ai/v2/voices/tc_VOICE_ID
```

---

## Parameters Reference

| Parameter | Type | Range / Values | Default |
|-----------|------|----------------|---------|
| `text` | string | — | required |
| `voice_id` | string | `tc_...` | required |
| `model` | string | `ssfm-v30`, `ssfm-v21` | `ssfm-v30` |
| `format` | string | `mp3`, `wav` | — |
| `emotion_preset` | string | `normal`, `happy`, `sad`, `angry`, `whisper`, `toneup`, `tonedown` | — |
| `pitch` | int | -12 to +12 semitones | 0 |
| `tempo` | float | 0.5 – 2.0 | 1.0 |
| `volume` | int | 0 – 200 | 100 |
| `seed` | int | any integer | -1 (random) |
| `language` | string | ISO 639-3 (`kor`, `eng`, …) | auto |
| `prev_text` | string | — | — |
| `next_text` | string | — | — |

`prev_text` / `next_text` improve prosody at sentence boundaries — use for consecutive lines.

**Note:** Not all voices support all emotion presets. `ssfm-v21` only supports `normal`, `happy`, `sad`, `angry`. Check `models[].emotions` from the voices endpoint first.

---

## Game Dialogue Workflow

Use this when generating NPC voice from dialogue files (e.g. output from the `writer` agent).

### Step 1: Find dialogue files

- Character name given → grep for speaker tag in `design/narrative/**/*.md`
- File path given → read directly
- No argument → list all files under `design/narrative/`

### Step 2: Show lines and get selection

```
[1] MERCHANT: "Can I help you find something?" (scene: tavern_intro)
[2] MERCHANT: "Special discount today." (scene: tavern_intro)
[3] MERCHANT: "Come again!" (scene: tavern_exit)
```

Use `AskUserQuestion` to confirm: which lines, which voice ID, emotion override if needed.

### Step 3: Generate and save

Output path: `assets/audio/dialogue/{character}/{scene}_{index}.mp3`

```bash
mkdir -p assets/audio/dialogue/merchant
curl -s -X POST \
  -H "X-API-Key: $TYPECAST_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"text": "Can I help you find something?", "voice_id": "tc_...", "model": "ssfm-v30", "format": "mp3", "emotion_preset": "normal"}' \
  https://api.typecast.ai/v1/text-to-speech \
  -o assets/audio/dialogue/merchant/tavern_intro_001.mp3
```

### Dialogue File Format (writer agent output)

```markdown
## MERCHANT [emotion: neutral]
> "Can I help you find something?"
*Context: Player enters tavern for the first time.*
```

Parse `## SPEAKER [emotion: X]` and quoted lines `> "..."`.

### Emotion Mapping

| Dialogue annotation | emotion_preset |
|---------------------|----------------|
| neutral / normal | normal |
| happy / excited | happy |
| sad / grieving | sad |
| angry / furious | angry |
| whisper / secret | whisper |
| (anything else) | normal |
