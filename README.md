# heygen-shorts-skill

A Claude skill that automates YouTube Shorts production using HeyGen's AI avatar API.

**Pipeline:** Script generation → HeyGen API render → Landscape detection/fix → Whisper caption burn → YouTube upload

## What it does

Give it a topic and it handles everything:

1. **Writes the script** using one of three voice archetypes (Explainer, Advocate, Guide) optimized for short-form retention
2. **Renders the video** via HeyGen's REST API — no browser automation
3. **Detects and fixes letterboxing** when HeyGen returns a landscape avatar in a portrait canvas
4. **Burns word-level captions** using OpenAI Whisper for timestamps + ffmpeg ASS subtitles with active-word highlighting
5. **Uploads to YouTube** with metadata, playlist assignment, and pinned comment

## Install

Download `heygen-shorts-skill.skill` from [Releases](../../releases) and install it in Claude Desktop (Cowork) or Claude Code.

Or copy the `SKILL.md` file directly into your skills directory.

## Requirements

- [HeyGen API key](https://www.heygen.com/) (paid plan with API access)
- Python 3 with `requests`, `whisper`, `Pillow`, `numpy`
- `ffmpeg` installed and on PATH
- YouTube upload script (e.g., using Google's YouTube Data API v3)

## First run

The skill will interview you to create a `shorts-config.md` with your:

- HeyGen API key path
- Avatar roster (IDs, voice IDs, style notes)
- YouTube upload settings (playlist, privacy, upload script path)
- Branding (CTA, disclaimer)
- Queue file path (tracks which videos are done)

## Voice archetypes

| Archetype | Best for | Style |
|-----------|----------|-------|
| **Explainer** | How-to, educational | Calm, measured, plain English |
| **Advocate** | Myth-busting, bold claims | Punchy, direct, contrast-driven |
| **Guide** | Emotional, relatable | Warm, conversational, first-person |

## Caption system

The caption engine chunks words into natural reading phrases (2–5 words) using punctuation and pause detection, then renders them as ASS subtitles with:

- Active-word highlighting (color + scale bump)
- Two-line display split at phrase midpoint
- Configurable highlight color for brand matching

## License

MIT
