# AI-Powered YouTube Workflow

A complete Claude Code configuration for YouTube video production - from competitor research to ready-to-record scripts.

## What This Is

This is a **Claude Code skills and commands** setup that turns Claude into your YouTube production assistant. It automates:

- **Competitor Analysis** - Extract transcripts, hooks, and patterns from YouTube videos
- **Idea Generation** - Generate video ideas with virality scores
- **Script Writing** - Create scripts optimized for engagement and shorts
- **Presentation Generation** - Build interactive HTML slides for screen recording
- **Metadata Creation** - Generate titles, descriptions, tags with vidIQ validation
- **Performance Analysis** - Review your video analytics against benchmarks

## Skills Included

| Skill | Description |
|-------|-------------|
| `/new-youtube-video` | Create project folder structure with todo.md |
| `/video-research` | Analyze competitor videos, generate ideas and scripts |
| `/analyze-video-performance` | Review your video's analytics via YouTube Studio |
| `/video-presentation` | Generate HTML presentations for screen recording |
| `/shorts-presentation` | Create vertical 9:16 presentations for Shorts/TikTok/Reels |
| `/vidiq-metadata` | Generate optimized titles, descriptions, and tags |
| `/full-video-workflow` | Complete pre-production from URLs to ready-to-record |

## Key Features

### Fact Integrity Built-In
All skills enforce strict fact-checking:
- Only uses explicitly stated information from transcripts
- Requires source attribution for all claims
- Presents verification checkpoints before generating content
- Prevents AI hallucination in your scripts

### vidIQ Integration
Guided copy-paste workflows for keyword validation:
- No API required (works with free vidIQ accounts)
- Structured data collection format
- Graceful fallbacks when skipped

### Playwright MCP Integration
Uses browser automation for:
- YouTube transcript extraction
- YouTube Studio analytics access
- Competitor video analysis

## Installation

1. **Clone this repo** into your YouTube project folder:
   ```bash
   git clone https://github.com/YOUR_USERNAME/AI-Powered-YouTube-Workflow.git ~/YT
   ```

2. **Install Playwright MCP** in Claude Code:
   - Go to Claude Code settings
   - Add Playwright MCP server

3. **Set up folder structure**:
   ```
   ~/YT/
   ├── CLAUDE.md
   ├── .claude/
   │   ├── commands/
   │   └── skills/
   ├── Ideas/
   ├── In Progress/
   └── Uploaded/
   ```

4. **Start using**:
   ```
   /new-youtube-video
   ```

## Usage Examples

### Start a New Video Project
```
/new-youtube-video
```
Creates folder structure and todo.md for tracking.

### Analyze Competitors and Generate Script
```
/video-research

[Paste 1-10 YouTube URLs]
```
Extracts transcripts, identifies patterns, generates video ideas with scripts.

### Full Pre-Production Workflow
```
/full-video-workflow

[Paste competitor URLs]
```
Goes from competitor analysis → idea selection → script → presentation in one session.

### Create Presentation for Recording
```
/video-presentation
```
Generates interactive HTML slides optimized for screen recording.

### Generate YouTube Metadata
```
/vidiq-metadata
```
Creates optimized title, description, and tags with vidIQ validation.

## Project Folder Structure

Each video project contains:
```
Video Name/
├── todo.md                    # Progress tracker
├── 01_Script/
│   ├── script.md              # Final script
│   ├── research.md            # Sources and verification
│   └── metadata.md            # YouTube metadata
├── 02_Raw_Footage/
├── 03_Audio/
├── 04_Assets/
│   └── Graphics/
│       └── presentation.html  # Generated presentation
├── 05_Project_Files/
├── 06_Exports/
└── 07_Thumbnails/
```

## Requirements

- **Claude Code** (Claude's official CLI)
- **Playwright MCP** (for YouTube access)
- **vidIQ account** (free works, paid is better)

## License

MIT - Use freely, modify as needed.

---

Made with Claude Code for YouTube creators who want AI-assisted workflows without sacrificing fact integrity.
