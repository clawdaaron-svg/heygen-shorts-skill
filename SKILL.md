---
name: heygen-shorts-producer
description: "End-to-end YouTube Shorts production pipeline using HeyGen's avatar API. Generates a script, renders video via HeyGen API (no browser), burns word-level captions with Whisper + ffmpeg, and uploads to YouTube. Use this skill whenever someone wants to produce AI avatar short-form videos, create HeyGen API videos, build a Shorts pipeline, or automate YouTube Short production with talking-head avatars. Also trigger on: 'produce a short', 'next video', 'HeyGen short', 'avatar video', or any request to create short-form video content using AI avatars."
---

# HeyGen Shorts Producer

Fully autonomous pipeline: generate script → render via HeyGen API → burn captions → upload to YouTube.

No browser automation. All steps use REST APIs, local scripts, and CLI tools.

---

## Setup — What the user needs to provide

Before this skill can run, the user needs a small config structure. On first use, ask for these and save them to a `shorts-config.md` file in the user's project folder:

```markdown
# Shorts Config

## HeyGen
- API Key path: <path to file containing HeyGen API key>

## Avatars
| Role | Avatar ID | Voice ID | Style notes |
|------|-----------|----------|-------------|
| <role-name> | <avatar_id or look_id> | <voice_id> | <tone/style keywords> |

## YouTube
- Upload script path: <path to yt_upload_v2.py or equivalent>
- Default playlist: <playlist name>
- Default privacy: public

## Branding
- CTA: <default call-to-action line>
- Disclaimer: <legal/compliance disclaimer, if any>

## Queue
- Queue file path: <path to queue file tracking video topics>
```

If a config file already exists, read it. If not, interview the user and create one.

---

## Workflow

### Step 1 — Generate the script

Look up the next video in the queue file. Note the title, keyword/topic, and assigned avatar role.

Load the matching voice profile from **Voice Profiles** below. Write the script using **Script Rules** below.

**Word count validation:** Count words in the spoken script before proceeding. If it exceeds 120 words, trim it. Do not submit scripts over 120 words to HeyGen — the resulting video will exceed 60 seconds and won't qualify as a Short.

**Approval gate:** By default, proceed directly to Step 2 without waiting for approval. If the user triggered the skill with the word "review" (e.g., "run video 5 review"), present the script and wait for explicit approval before continuing.

Output format (hold in context):

```
[Spoken script — clean text only, no stage directions]

---
PRODUCTION NOTES (not spoken):
- Hashtags: #[3-4 relevant hashtags]
- Comment: "<CTA from config>"
```

---

### Step 2 — Generate video via HeyGen API

Generate the video **without** HeyGen captions — they don't reliably burn into the downloaded MP4. Captions are added locally in Step 2.5.

```python
import requests, time, urllib.request

api_key = open("<API_KEY_PATH>").read().strip()
BASE = "https://api.heygen.com"

AVATAR_ID  = "<from config>"
VOICE_ID   = "<from config>"
SCRIPT     = """<spoken script text>"""
VIDEO_NUM  = <N>
ROLE_NAME  = "<role>"

# 1. Submit generation job
payload = {
    "video_inputs": [{
        "character": {
            "type": "avatar",
            "avatar_id": AVATAR_ID,
            "avatar_style": "normal"
        },
        "voice": {
            "type": "text",
            "input_text": SCRIPT,
            "voice_id": VOICE_ID,
            "speed": 1.0
        }
    }],
    "dimension": {"width": 1080, "height": 1920}
}

r = requests.post(f"{BASE}/v2/video/generate",
                  headers={"X-Api-Key": api_key, "Content-Type": "application/json"},
                  json=payload)
video_id = r.json()["data"]["video_id"]
print(f"Submitted. video_id: {video_id}")

# 2. Poll until complete — 10 minute timeout
MAX_WAIT = 600
elapsed = 0
while elapsed < MAX_WAIT:
    time.sleep(15)
    elapsed += 15
    s = requests.get(f"{BASE}/v1/video_status.get?video_id={video_id}",
                     headers={"X-Api-Key": api_key}).json()["data"]
    status = s.get("status")
    print(f"  [{elapsed}s] status: {status}")
    if status == "completed":
        video_url = s["video_url"]
        break
    if status in ("failed", "error"):
        raise Exception(f"HeyGen failed: {s}")
else:
    raise Exception(f"HeyGen timed out after {MAX_WAIT}s. video_id: {video_id}. Check manually.")

# 3. Download
out_path = f"<DOWNLOAD_DIR>/short_v{VIDEO_NUM}_{ROLE_NAME}.mp4"
urllib.request.urlretrieve(video_url, out_path)
print(f"Downloaded to: {out_path}")
```

Run via `start_process`. Use `nohup` + background process + poll log file to avoid MCP 60-second timeout.

---

### Step 2.25 — Landscape Detection & Correction

HeyGen sometimes letterboxes the video (landscape avatar rendered inside a portrait canvas). Detect and fix this so the final Short fills the frame properly.

```python
from PIL import Image
import numpy as np, subprocess

video_path = f"<DOWNLOAD_DIR>/short_v{VIDEO_NUM}_{ROLE_NAME}.mp4"
frame_path = f"/tmp/short_v{VIDEO_NUM}_frame.png"

# Extract a frame at ~4 seconds (past any intro fade)
subprocess.run(["ffmpeg", "-y", "-ss", "4", "-i", video_path, "-frames:v", "1", frame_path], check=True)

img = Image.open(frame_path).convert("RGB")
arr = np.array(img)
row_means = arr.mean(axis=(1, 2))
non_white = np.where(row_means < 245)[0]
content_height = non_white[-1] - non_white[0] if len(non_white) > 0 else img.height

if content_height < img.height * 0.85:
    # Letterboxed — crop to content, scale up, pad with black bars
    top_row = int(non_white[0])
    content_h = int(content_height)
    padded_path = f"/tmp/short_v{VIDEO_NUM}_{ROLE_NAME}_padded.mp4"
    subprocess.run([
        "ffmpeg", "-y", "-i", video_path,
        "-vf", f"crop=1080:{content_h}:0:{top_row},scale=-2:1080:flags=lanczos,crop=1080:1080,pad=1080:1920:0:420:black",
        "-c:a", "copy", padded_path
    ], check=True)
    video_path = padded_path
    CAPTION_MARGIN_V = 500   # captions inside the visible content area
    print(f"Landscape detected ({content_h}px content). Padded to portrait.")
else:
    CAPTION_MARGIN_V = 288   # standard portrait caption position
    print("Portrait native. No padding needed.")
```

Use `video_path` (which may now point to the padded file) for all subsequent steps.

---

### Step 2.5 — Burn captions with Whisper + ffmpeg

HeyGen's API `caption: True` flag does not reliably burn captions into the downloaded MP4. This step uses OpenAI's Whisper for precise word-level timestamps and ffmpeg to render styled, animated captions — the kind that perform well on Shorts/Reels/TikTok.

**2.5a — Extract word timestamps with Whisper:**

```python
import whisper, json

model = whisper.load_model("base")
result = model.transcribe("<video_path>", word_timestamps=True)

words = []
for seg in result["segments"]:
    for w in seg.get("words", []):
        words.append({"word": w["word"].strip(), "start": round(w["start"], 3), "end": round(w["end"], 3)})

with open("<DOWNLOAD_DIR>/short_v<N>_words.json", "w") as f:
    json.dump(words, f, indent=2)
```

**2.5b — Generate ASS subtitle file with phrase-aware chunking:**

The chunking logic groups words into natural reading phrases rather than fixed-width blocks. This matters because viewers read captions in phrases, and poorly chunked text forces re-reading.

Rules:
- Break chunks at punctuation (`.` `,` `?` `!`) or natural pauses (>0.2s gap between words)
- Keep chunks 2–5 words
- Display 2 lines per chunk (split at midpoint)
- Active word: highlight color + 10% scale bump (`\fscx110\fscy110`)
- Inactive words: white with black outline
- Style: Arial Bold, size 77, outline 6px, shadow 3px

The active-word highlight color defaults to sage green (`\c&H0080B090&`). Change this to match the user's brand if they specify one.

```python
import json

with open("<DOWNLOAD_DIR>/short_v<N>_words.json") as f:
    words = json.load(f)

HIGHLIGHT_COLOR = r"\c&H0080B090&"  # sage green — change to match brand

# Phrase-aware chunking
chunks, current = [], []
for i, w in enumerate(words):
    current.append(w)
    is_punct = w["word"].endswith((".", ",", "?", "!"))
    has_gap = (i + 1 < len(words) and words[i+1]["start"] - w["end"] > 0.2)
    if len(current) >= 5 or (len(current) >= 2 and (is_punct or has_gap)):
        chunks.append(current)
        current = []
if current:
    chunks.append(current)

ass = (
    "[Script Info]\n"
    "Title: Short-form Captions\n"
    "ScriptType: v4.00+\n"
    "PlayResX: 1080\n"
    "PlayResY: 1920\n"
    "WrapStyle: 0\n\n"
    "[V4+ Styles]\n"
    "Format: Name, Fontname, Fontsize, PrimaryColour, SecondaryColour, OutlineColour, BackColour, Bold, Italic, Underline, StrikeOut, ScaleX, ScaleY, Spacing, Angle, BorderStyle, Outline, Shadow, Alignment, MarginL, MarginR, MarginV, Encoding\n"
    f"Style: Default,Arial,77,&H00FFFFFF,&H00FFFFFF,&H00000000,&H40000000,-1,0,0,0,100,100,0,0,1,6,3,2,40,40,{CAPTION_MARGIN_V},1\n\n"
    "[Events]\n"
    "Format: Layer, Start, End, Style, Name, MarginL, MarginR, MarginV, Effect, Text\n"
)

def fmt(s):
    h, m, sec, cs = int(s//3600), int((s%3600)//60), int(s%60), int((s%1)*100)
    return f"{h}:{m:02d}:{sec:02d}.{cs:02d}"

for chunk in chunks:
    mid = max(len(chunk) // 2, 1)
    line1, line2 = chunk[:mid], chunk[mid:]
    for wi, active in enumerate(chunk):
        ws = active["start"]
        we = chunk[wi+1]["start"] if wi+1 < len(chunk) else active["end"]
        if len(chunk) == 1:
            l1 = "{" + HIGHLIGHT_COLOR + r"\fscx110\fscy110}" + chunk[0]["word"] + r"{\r}"
            ass += f"Dialogue: 0,{fmt(ws)},{fmt(we)},Default,,0,0,0,,{l1}\n"
        else:
            l1 = " ".join(
                "{" + HIGHLIGHT_COLOR + r"\fscx110\fscy110}" + w["word"] + r"{\r}" if j == wi else w["word"]
                for j, w in enumerate(line1))
            l2 = " ".join(
                "{" + HIGHLIGHT_COLOR + r"\fscx110\fscy110}" + w["word"] + r"{\r}" if (j+mid) == wi else w["word"]
                for j, w in enumerate(line2))
            ass += f"Dialogue: 0,{fmt(ws)},{fmt(we)},Default,,0,0,0,,{l1}\\N{l2}\n"

with open("<DOWNLOAD_DIR>/short_v<N>.ass", "w") as f:
    f.write(ass)
```

**2.5c — Burn captions into video with ffmpeg:**

```bash
ffmpeg -y -i <video_path> \
  -vf "ass=<DOWNLOAD_DIR>/short_v<N>.ass" \
  -c:a copy \
  <DOWNLOAD_DIR>/short_v<N>_<role>_captioned.mp4
```

Use the `_captioned.mp4` file for the YouTube upload in Step 3.

---

### Step 3 — Upload to YouTube

Write a JSON config file, then run the upload script.

```python
import json
config = {
    "title": "<title from queue>",
    "description": "<2-sentence topic summary>\n\n<CTA from config>\n\n<disclaimer from config>",
    "tags": ["<3-5 relevant tags>"],
    "video_path": "<DOWNLOAD_DIR>/short_v{N}_{role}_captioned.mp4",
    "playlist": "<playlist from config>",
    "privacy": "<privacy from config>",
    "comment": "<CTA from config>"
}
with open("<DOWNLOAD_DIR>/upload_config.json", "w") as f:
    json.dump(config, f, indent=2)
```

```bash
cd <UPLOAD_SCRIPT_DIR> && python3 <upload_script> upload_config.json
```

This uploads the video, adds it to the playlist, and posts the CTA comment.

---

### Step 4 — Update queue and report

Update the queue file: mark this video as done.

Report back:

```
Video #[N] published — "[title]"
   Avatar: [role] | HeyGen video_id: [id]
Next up: Video #[N+1] — "[title]" (Avatar: [role])
```

If the queue is complete:
```
Video #[N] published. Queue complete.
```

---

## Voice Profiles

These are archetype profiles. The user should customize names and style notes in their config, but the archetypes provide a useful starting framework for short-form video.

### The Explainer
- Tone: Clear, calm, educational. Like a knowledgeable friend walking you through a process.
- Pacing: Measured. Slightly slower on key facts.
- Language: Plain English. No jargon unless immediately defined. Short sentences.
- Avoid: Filler phrases, hedging, overly technical language.

### The Advocate
- Tone: Direct, persuasive, slightly bold. Challenges assumptions. Stops the scroll.
- Pacing: Punchy. Short sentences. Natural pauses after bold claims.
- Language: Confident declaratives. Uses contrast: "Most people think X. Here's the truth."
- Avoid: Salesy language, generic CTAs, softening bold claims unnecessarily.

### The Guide
- Tone: Warm, human, emotionally grounded. Speaks from experience, not expertise.
- Pacing: Slower on emotional beats. Conversational.
- Language: First-person where natural. Empathetic without being pitying.
- Avoid: Clinical language, pushy CTAs, anything that feels like a pitch.

---

## Script Rules

**Hard limit: 45 seconds — approx 120 words max.** Count words before submitting. Self-correct if over. This matters because YouTube Shorts must be under 60 seconds, and you need buffer for pacing.

**No em dashes.** HeyGen's TTS engine handles periods and commas well but stumbles on em dashes. Use periods, commas, or "to" ranges instead.

**Structure:**

```
[HOOK — first 2 seconds]
Start with the answer, the number, or the bold claim.
Never open with a generic empathy setup ("If you're going through...").

[BODY — 3–4 sentences]
One idea per sentence. No filler transitions.
Viewer should feel smarter by second 20.

[CTA]
Single action. Direct.
Pull from the CTA in the user's config.
Guide-style videos: softer CTA acceptable.

[DISCLAIMER — if applicable]
Pull from config. Spoken fast or displayed on-screen.
```

**Hook formats by archetype:**

Explainer — lead with the fact or number:
- "The average cost ranges from $150 to $15,000. Here's what controls that number."

Advocate — lead with the contrast or bold claim:
- "Most people think you need a lawyer for this. You don't."

Guide — lead with the feeling or relatable truth:
- "I thought this would mean months of fighting and thousands of dollars. I was wrong."
