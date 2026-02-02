# TRP1 AI Content Generation Challenge - Submission

**Candidate:** Zerubabel
**Date:** February 2, 2026
**Time Spent:** ~2 hours

---

## 1. Environment Setup Documentation

### APIs Configured
- **Google Gemini API** - Used for Lyria music generation
- API Key obtained from [Google AI Studio](https://aistudio.google.com/)

### Installation Steps
```bash
# Install uv package manager
curl -LsSf https://astral.sh/uv/install.sh | sh

# Setup project
cp .env.example .env
# Added GEMINI_API_KEY to .env

# Install dependencies
uv sync

# Verify installation
uv run ai-content --help
uv run ai-content list-providers
uv run ai-content list-presets
```

### Issues Encountered & Resolutions

| Issue | Resolution |
|-------|------------|
| Initial API key had extra character prefix | Regenerated key from Google AI Studio |
| Veo SDK error: `GenerateVideoConfig` not found | Fixed: Changed to `GenerateVideosConfig` (plural) |
| Veo SDK error: `generate_video` method missing | Fixed: Changed to `generate_videos` (plural) |
| Veo error: `allow_adult` not supported | Removed `person_generation` parameter |
| Veo rate limit (429 quota exhausted) | Workaround: Used FFmpeg to create video from image + audio |
| FFmpeg: height not divisible by 2 | Added scale filter to make dimensions even |

---

## 2. Codebase Understanding

### Architecture Overview

```
src/ai_content/
├── core/           # Protocols, Registry, Result, Exceptions
│   ├── registry.py # Provider registration via decorators
│   ├── result.py   # GenerationResult dataclass
│   └── exceptions.py
├── config/         # Pydantic Settings
├── providers/      # Provider implementations
│   ├── google/     # Lyria (music), Veo (video), Imagen (image)
│   ├── aimlapi/    # MiniMax (music with vocals)
│   └── kling/      # KlingAI video
├── presets/        # Music and video style presets
├── pipelines/      # Orchestration (future)
└── cli/            # Typer CLI commands
```

### Key Insights

1. **Registry Pattern**: Providers register via `@ProviderRegistry.register_*` decorators
2. **Async-First**: All I/O operations are async
3. **Result Objects**: Providers return `GenerationResult` instead of raising exceptions
4. **Lazy Loading**: API clients are initialized only when first used

### Provider Capabilities

| Provider | Type | Features |
|----------|------|----------|
| **Lyria** | Music | Instrumental, multiple styles, BPM control |
| **MiniMax** | Music | Supports vocals/lyrics (requires AIMLAPI) |
| **Veo** | Video | Text-to-video, image-to-video |
| **Kling** | Video | Alternative video provider |
| **Imagen** | Image | Text-to-image |

### Available Presets

**Music Presets:**
- jazz (95 BPM, nostalgic)
- blues (72 BPM, soulful)
- ethiopian-jazz (85 BPM, mystical)
- cinematic (100 BPM, epic)
- electronic (128 BPM, euphoric)
- ambient (60 BPM, peaceful)
- lofi (85 BPM, relaxed)

**Video Presets:**
- nature (16:9)
- urban (21:9)
- space (16:9)
- abstract (1:1)
- portrait (9:16)

---

## 3. Generation Log

### Audio Generation

**Command:**
```bash
uv run python examples/lyria_example_ethiopian.py --style ethio-jazz --duration 30
```

**Output:**
- File: `exports/ethio_jazz_instrumental.wav`
- Duration: 26 seconds
- Size: 4.9 MB
- Style: Ethio-Jazz Fusion (Mulatu Astatke inspired)

**Prompt Used:**
Ethiopian Jazz fusion with vibraphon melodic lines, African rhythms, brass section, and groovy bass.

### Video Generation

**Initial Attempt (Veo):**
```bash
uv run ai-content video -p "Beautiful nature scene with mountains, flowing river, and sunset" --provider veo
```
Result: Failed due to API rate limit

**Workaround (FFmpeg):**
```bash
ffmpeg -loop 1 -i MULATU_ASTATKE.jpg -i exports/ethio_jazz_instrumental.wav \
  -vf "scale=822:548" -c:v libx264 -tune stillimage -c:a aac -b:a 192k \
  -pix_fmt yuv420p -shortest output/ethio_jazz_video.mp4
```

**Output:**
- File: `output/ethio_jazz_video.mp4`
- Duration: 26 seconds
- Size: 938 KB
- Content: Mulatu Astatke image with Ethio-Jazz audio

---

## 4. Challenges & Solutions

### Challenge 1: SDK Version Mismatch
The Veo provider code used outdated SDK method names.

**Solution:** Updated `veo.py`:
- `GenerateVideoConfig` → `GenerateVideosConfig`
- `generate_video()` → `generate_videos()`

### Challenge 2: API Parameter Not Supported
`person_generation="allow_adult"` was rejected by the API.

**Solution:** Removed the parameter from the config.

### Challenge 3: Rate Limiting
Google API quota was exhausted after multiple attempts.

**Solution:** Used FFmpeg to create video from existing image and generated audio instead of waiting for rate limit reset.

### Challenge 4: FFmpeg Dimension Error
Image height (549px) was odd, causing libx264 to fail.

**Solution:** Added `-vf "scale=822:548"` to make dimensions even.

---

## 5. Insights & Learnings

### What Surprised Me
1. The Ethiopian fusion presets (`lyria_example_ethiopian.py`) were a nice cultural touch
2. The SDK API changed (plural vs singular method names) - importance of checking actual SDK
3. Rate limits can hit quickly on free tier

### What I Would Improve
1. Add better error messages that suggest fixes (e.g., "Try generate_videos instead")
2. Add automatic retry with exponential backoff for rate limits
3. Include fallback providers when primary fails
4. Add more video generation examples with FFmpeg workarounds

### Comparison to Other AI Tools
- **Suno/Udio**: More consumer-focused, less programmatic control
- **Runway**: More flexible video generation, but requires separate API
- **This codebase**: Great for automation pipelines, good preset system

---

## 6. Links

### YouTube Video
- **URL:** [TODO: Add YouTube link after upload]
- **Title:** [TRP1] Zerubabel - Ethio-Jazz Fusion Music Video

### GitHub Repository
- **URL:** https://github.com/10xac/trp1-ai-artist

### Generated Files
- Audio: `exports/ethio_jazz_instrumental.wav`
- Video: `output/ethio_jazz_video.mp4`

---

## Submission Checklist

- [x] Environment setup completed
- [x] API keys configured (Google Gemini)
- [x] Codebase explored and documented
- [x] Audio generated (Ethio-Jazz, 26s)
- [x] Video created (FFmpeg workaround)
- [x] SUBMISSION.md completed
- [ ] YouTube upload
- [ ] Links added to submission
