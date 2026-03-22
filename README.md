# YouTube Video Research — OpenClaw Skill

Multimodal YouTube video analysis skill for OpenClaw, powered by Gemini 3.1 Pro. Watches video files and extracts technical commands, code snippets, and structured documentation.

## Installation on Hostinger VPS

### Prerequisites

- OpenClaw instance running at `/docker/openclaw-m4le/`
- Docker and Docker Compose installed
- Gemini API key with access to Gemini 3.1 Pro

### Step 1: Create the skill directory

```bash
ssh root@your-hostinger-vps
mkdir -p /docker/openclaw-m4le/skills/youtube-research
```

### Step 2: Copy the skill definition

```bash
# From your local machine
scp SKILL.md root@your-hostinger-vps:/docker/openclaw-m4le/skills/youtube-research/SKILL.md
```

Or clone directly on the VPS:

```bash
cd /docker/openclaw-m4le/skills/youtube-research
git clone https://github.com/your-username/Agentic-YouTube-Research.git .
```

### Step 3: Configure the Gemini API key

Add your API key to the OpenClaw environment:

```bash
# Edit the OpenClaw environment file
nano /docker/openclaw-m4le/.env
```

Add or update:

```env
GEMINI_API_KEY=your-gemini-3.1-pro-api-key
```

### Step 4: Register the skill

```bash
cd /docker/openclaw-m4le
docker compose exec openclaw openclaw skill register ./skills/youtube-research/SKILL.md
```

### Step 5: Restart the container

```bash
docker compose restart openclaw
```

### Step 6: Verify

```bash
docker compose exec openclaw openclaw skill list
```

You should see `youtube-video-research` in the output.

## Usage

### Extract commands from a video

```
/youtube-video-research video_file=./video.mp4 analysis_mode=commands
```

### Generate full documentation

```
/youtube-video-research video_file=./video.mp4 analysis_mode=full_docs output_format=markdown
```

### Extract code snippets only

```
/youtube-video-research video_file=./video.mp4 analysis_mode=code_extraction focus_keywords=["python","fastapi"]
```

### Quick summary

```
/youtube-video-research video_file=./video.mp4 analysis_mode=summary
```

## Leveraging Gemini's 2M Context Window for Deep Video Research

Gemini 3.1 Pro's 2-million-token context window fundamentally changes what's possible with video analysis. Here's how to use it effectively.

### Why 2M tokens matters for video

A single hour of video consumes roughly 600K–800K tokens when processed multimodally (visual frames + audio transcription). With a 2M context window, you can:

- **Analyze a full 2-hour tutorial** in a single pass — no chunking, no lost context between segments
- **Cross-reference multiple videos** by loading 2–3 shorter videos together and asking comparative questions
- **Combine video + documentation**: load a video alongside its official docs, README, or source repo to verify accuracy and fill gaps

### Multi-video research sessions

Load multiple related videos into a single context to:

1. **Build a complete learning path** — analyze an intro, intermediate, and advanced tutorial together
2. **Detect contradictions** — find where different instructors give conflicting advice
3. **Deduplicate commands** — merge overlapping tutorials into one canonical command list

Example:

```
/youtube-video-research video_file=./part1.mp4,./part2.mp4,./part3.mp4 analysis_mode=full_docs
```

### Deep documentation research pattern

For maximum depth, combine video analysis with text context:

1. **Download** the video and any referenced documentation
2. **First pass** — run `summary` mode to understand the video's structure
3. **Second pass** — run `full_docs` mode with `focus_keywords` targeting the specific technologies
4. **Third pass** — run `code_extraction` for all implementable code
5. **Combine** — use the remaining context window to cross-reference extracted content with official documentation for accuracy

### Token budget planning

| Content Type                 | Approximate Tokens |
| ---------------------------- | ------------------ |
| 1 hour video (multimodal)    | ~700K              |
| 10-page technical doc        | ~15K               |
| Medium source code repo      | ~100K              |
| Conversation/instructions    | ~5K                |

This means in a single 2M context you can fit: **1 full-length video + supporting docs + source code + analysis instructions** — with room to spare.

### Best practices

- **Trim videos** before upload when only a portion is relevant. Use `timestamp_range` to focus analysis.
- **Use `focus_keywords`** to guide the model's attention on specific technologies — especially important for longer videos where token budget matters.
- **Batch related videos** rather than processing one at a time, so the model can synthesize across sources.
- **Cache results** — store extracted commands and docs locally to avoid reprocessing the same video.

## File Structure

```
/docker/openclaw-m4le/skills/youtube-research/
├── SKILL.md      # OpenClaw skill definition
└── README.md     # This file
```

## License

MIT
