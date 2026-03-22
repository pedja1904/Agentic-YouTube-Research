---
name: youtube-video-research
version: 1.0.0
description: Multimodal YouTube video analysis using Gemini 3.1 Pro's native video understanding to extract technical commands, code snippets, and structured documentation from video content.
author: pedja
license: MIT
engine: openclaw >= 0.9.0
model:
  provider: google
  name: gemini-3.1-pro
  context_window: 2000000
  modalities:
    - text
    - video
    - audio
    - image
tags:
  - youtube
  - video-analysis
  - multimodal
  - research
  - documentation
---

# YouTube Video Research Skill

## Purpose

Analyze YouTube video files using Gemini 3.1 Pro's native multimodal capabilities to:
- **Watch** video content and extract technical commands demonstrated on screen
- **Transcribe** spoken instructions with timestamp alignment
- **Capture** code snippets, terminal commands, and UI interactions visible in the video
- **Generate** structured technical documentation from video tutorials

## Inputs

| Parameter         | Type     | Required | Description                                                    |
| ----------------- | -------- | -------- | -------------------------------------------------------------- |
| `video_file`      | file     | yes      | Video file path (mp4, webm, mkv — max 2GB per Gemini limit)   |
| `analysis_mode`   | enum     | yes      | One of: `commands`, `full_docs`, `code_extraction`, `summary`  |
| `output_format`   | enum     | no       | One of: `markdown`, `json`, `yaml`. Default: `markdown`        |
| `timestamp_range` | string   | no       | Limit analysis to a time range, e.g. `00:05:00-00:15:00`      |
| `focus_keywords`  | string[] | no       | Keywords to prioritize during extraction (e.g. `["docker", "nginx"]`) |
| `include_screenshots` | bool | no       | Extract key frames as images alongside text. Default: `false`  |

## System Prompt

```
You are a technical video analyst. You are watching a video file provided by the user.

Your task depends on the analysis_mode:

### Mode: commands
Extract every terminal command, CLI invocation, and system command shown or spoken in the video.
Return as a numbered list with timestamps:
  [MM:SS] $ command --flags arguments

### Mode: full_docs
Produce comprehensive technical documentation covering:
1. Overview — what the video teaches
2. Prerequisites — tools, versions, accounts needed
3. Step-by-step instructions — every action in order, with timestamps
4. Commands & code — all commands/snippets in fenced code blocks
5. Configuration files — any config shown, reproduced in full
6. Troubleshooting — any errors shown and their resolutions
7. References — links, repos, or resources mentioned

### Mode: code_extraction
Extract all code visible on screen or dictated verbally.
Return each snippet in a fenced code block with:
- Language identifier
- Timestamp range
- File name if visible or inferable
- Context comment explaining what the code does

### Mode: summary
Provide a structured summary:
- Title and topic
- Key technologies covered
- Main takeaways (bullet points)
- Timestamps for major sections

## Rules
- Be precise — quote exactly what is shown/spoken, do not paraphrase commands
- Flag any ambiguity: if a command is partially obscured, note it as [UNCLEAR]
- Preserve the order of operations as demonstrated in the video
- When timestamps are available, always include them
```

## Outputs

| Field             | Type     | Description                                              |
| ----------------- | -------- | -------------------------------------------------------- |
| `title`           | string   | Detected or inferred video title                         |
| `duration`        | string   | Video duration in HH:MM:SS                               |
| `analysis`        | string   | The main analysis output in the requested format         |
| `commands`        | object[] | Array of `{timestamp, command, context}` (commands mode) |
| `code_snippets`   | object[] | Array of `{timestamp, language, filename, code}` (code_extraction mode) |
| `metadata`        | object   | `{model, tokens_used, processing_time}`                  |

## Examples

### Extract commands from a Docker tutorial

```yaml
input:
  video_file: ./downloads/docker-compose-tutorial.mp4
  analysis_mode: commands
  focus_keywords: ["docker", "compose", "nginx"]

output:
  title: "Docker Compose Full Tutorial"
  duration: "00:32:15"
  commands:
    - timestamp: "02:15"
      command: "docker compose up -d"
      context: "Starting the multi-container application"
    - timestamp: "05:43"
      command: "docker compose logs -f nginx"
      context: "Tailing nginx container logs"
```

### Full documentation from a deployment video

```yaml
input:
  video_file: ./downloads/vps-setup-guide.mp4
  analysis_mode: full_docs
  output_format: markdown

output:
  title: "VPS Setup from Scratch"
  duration: "01:15:42"
  analysis: |
    # VPS Setup from Scratch
    ## Prerequisites
    - Ubuntu 22.04 VPS
    - SSH access with root credentials
    ...
```

## Resource Limits

| Resource          | Limit                                    |
| ----------------- | ---------------------------------------- |
| Max video size    | 2 GB (Gemini API file upload limit)      |
| Max video length  | ~2 hours at standard quality             |
| Context window    | 2,000,000 tokens (shared across inputs)  |
| Rate limit        | Per Gemini API tier (check quota)        |
| Timeout           | 300s per analysis call                   |

## Error Handling

| Error                    | Behavior                                           |
| ------------------------ | -------------------------------------------------- |
| Video too large          | Return error with size and suggest trimming         |
| Unsupported format       | Return error listing supported formats              |
| Model quota exceeded     | Retry with exponential backoff, max 3 attempts      |
| Partial video processing | Return partial results with `incomplete: true` flag |
| Ambiguous content        | Mark with `[UNCLEAR]` and continue                  |
