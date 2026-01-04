# AI-Powered YouTube Video Production Assistant

A complete Claude Code workflow for YouTube video production - from competitor research to ready-to-record scripts.

## What This Is

This is a Claude Code project configuration that turns Claude into your YouTube production assistant. It includes:

- **7 Skills** for different stages of video production
- **Slash commands** to invoke each skill
- **Fact integrity rules** to prevent AI hallucination
- **vidIQ integration** via guided copy-paste workflows

---

## FACT INTEGRITY RULES (GLOBAL - APPLIES TO ALL SKILLS)

**These rules are NON-NEGOTIABLE. Credibility is your channel's foundation.**

### Never Infer - Only Extract
1. **From transcripts:** Only quote what was EXPLICITLY said. Never paraphrase into stronger claims.
2. **From web search:** Only use facts with direct source URLs. Never synthesize unsourced conclusions.
3. **Statistics:** Must have exact source + date. Never round, estimate, or "update" old numbers.
4. **Quotes:** Must be verbatim. Never reconstruct from memory or paraphrase as direct quotes.

### Source Attribution Required
Every factual claim in scripts, research, or presentations must have ONE of:
- `[TRANSCRIPT: Video Title, timestamp]` - From video transcript
- `[SOURCE: URL]` - From web search with verifiable link
- `[USER PROVIDED]` - User stated this directly
- `[OPINION]` - Clearly marked as opinion, not fact

### Red Flags - STOP and Verify
If you find yourself writing any of these, STOP immediately:
- "Studies show..." → Which study? Citation required.
- "Experts say..." → Which expert? Quote source required.
- "Recently..." → Exact date required.
- "Approximately..." → Get exact number or clearly mark as estimate.
- "It's known that..." → Source required.
- Numbers without attribution → Where did this come from?

### When Information is Unclear
- Say "I could not verify this claim"
- Do NOT fill gaps with plausible-sounding information
- Ask user to provide source if critical to script
- Mark unverifiable claims: `Source video claims [X], but no official source found`

### Verification Checkpoint
Before generating any script or content, present a verification checkpoint:
- List all extracted claims with their sources
- Categorize: ✅ Verified | ⚠️ Unverified | ❌ Cannot Use
- Get user approval before proceeding

---

## Directory Structure

Set up your YouTube folder like this:

```
~/YT/                                  # Main YouTube folder
├── CLAUDE.md                          # This file (project instructions)
├── .claude/                           # Claude Code configuration
│   ├── commands/                      # Slash command definitions
│   │   ├── new-youtube-video.md
│   │   ├── video-research.md
│   │   ├── analyze-video-performance.md
│   │   ├── video-presentation.md
│   │   ├── shorts-presentation.md
│   │   ├── vidiq-metadata.md
│   │   └── full-video-workflow.md
│   └── skills/                        # Skill implementations
│       ├── new-youtube-video-skill/
│       ├── video-research-skill/
│       ├── analyze-video-performance-skill/
│       ├── video-presentation-skill/
│       ├── shorts-presentation-skill/
│       ├── vidiq-metadata-skill/
│       └── full-video-workflow-skill/
├── Ideas/                             # Video concepts in development
├── In Progress/                       # Active video projects
└── Uploaded/                          # Completed published videos
```

**Video project folders** (in Ideas/, In Progress/, or Uploaded/) each contain:
- `todo.md` - Progress tracker (REQUIRED)
- `01_Script/` - Scripts and research
- `02_Raw_Footage/` - Screen recordings and face cam
- `03_Audio/` - Original and processed audio
- `04_Assets/` - B-roll, graphics, music
- `05_Project_Files/` - Video editor project files
- `06_Exports/` - Final renders
- `07_Thumbnails/` - Thumbnail exports

## Available Skills

### `/new-youtube-video`
Creates a new video project with folder structure and todo.md. Use when:
- "I want to create a new YouTube video"
- "New video"
- "Start a new video project"

### `/video-research`
Analyzes YouTube video URLs and generates optimized scripts. Use when:
- "Analyze these videos: [URLs]"
- "Research these competitors"
- "Generate ideas from these videos"
- User provides 1-10 YouTube video links

### `/analyze-video-performance`
Analyzes your uploaded video's performance using YouTube Studio analytics via Playwright MCP. Compares against competitor benchmarks. Use when:
- "How is my video doing?"
- "Analyze [video name] performance"
- "Compare my video to competitors"
- "Let's reflect on [video]"
- "Check my analytics"

### `/video-presentation`
**GENERIC** skill that generates interactive HTML presentations for ANY video type. Creates self-contained files with various slide types. Use when:
- "Create a presentation for my video"
- "Make slides for this script"
- "I need visual aids for screen recording"
- After ANY video script is generated

**Features:**
- Asks detailed questions about design, content, and animations
- Multiple themes: Dark Tech, Dark Finance, Dark Creative, Light Clean, Warm
- Slide types: Title, Text, Comparison, Steps, Stats, Calculator, Verdict, Quote, Source, Code, CTA, Timeline, Pros/Cons
- Click-to-advance for easy screen recording
- Presenter notes (N key) hidden from recording

### `/shorts-presentation`
Creates vertical (9:16) animated presentations for YouTube Shorts, TikTok, and Reels. Optimized for 30-60 second content.

**Triggers:**
- "Create a short" / "new short" / "short video"
- "Make a shorts presentation"
- "YouTube Short" / "TikTok" / "Reel"
- "Vertical video" / "9:16"

**Features:**
- 1080x1920 vertical format (FIXED dimensions, NOT percentages)
- Large, bold typography (minimum 48px)
- High contrast colors for mobile viewing
- Fast-paced slide design (3-5 seconds per slide)
- Fetches YouTube transcripts via Playwright MCP
- Verifies facts via WebSearch before including
- Creates `narration-guide.md` for shorts

### `/vidiq-metadata`
Generates YouTube-ready metadata (title, description, tags, hashtags) with vidIQ validation via guided copy-paste workflow. Use when:
- "Generate metadata"
- "Create metadata for [video]"
- "Prepare for upload"
- "I need title, description, and tags"
- After script is complete and ready for upload

**Features:**
- Structured copy-paste workflow for vidIQ data (no automation required)
- Keyword validation with score, volume, competition, trend
- Title optimization with vidIQ AI suggestions
- Tag generation from keywords + competitor analysis
- Graceful fallbacks if vidIQ is skipped or unavailable
- Creates `metadata.md` with copy-paste ready sections
- Pre-upload checklist included

### `/full-video-workflow`
**Complete pre-production workflow** that chains research → ideation → project creation → script → presentation in one seamless flow. Use when:
- "Full workflow"
- "Complete pre-production"
- "Research and create video"
- "Analyze competitors and make a video"
- User wants to go from competitor URLs to ready-to-record in one session

**Features:**
- Analyzes 1-10 competitor videos via Playwright MCP
- Generates 3-5 video ideas with virality scores
- Creates full project folder structure
- Runs VERIFICATION CHECKPOINT (fact integrity)
- Generates adaptive script (structure fits content type)
- Prompts for vidIQ validation and AI review
- Offers presentation generation at the end
- Creates research.md and todo.md automatically

---

## CRITICAL: todo.md Management

**Every video project MUST have a todo.md file.** This is the single source of truth for progress.

### When to Update todo.md

| User Says | Action |
|-----------|--------|
| "I finished [task]" | Read todo.md, mark task complete, update phase/timestamp, show next steps |
| "What's next?" | Read todo.md, show current phase and next incomplete task |
| "I want to work on [video]" | Find that video's todo.md, show current status |
| "Update my progress" | Ask what they completed, update todo.md |

### How to Update todo.md

1. Read the current `~/YT/[Video Name]/todo.md`
2. Change `- [ ]` to `- [x]` for completed items
3. Update `**Current Phase:**` to match actual progress
4. Update `**Last Updated:**` to current date/time
5. Save the file
6. Tell user what's next

---

## vidIQ Integration

Since vidIQ has no API, use this streamlined copy-paste workflow:

### When User Needs Keyword Validation

**Step 1 - Claude provides search terms:**
```
Quick vidIQ Check needed!

1. Go to: https://vidiq.com → Keywords Tool
2. Search these terms (pick best 2-3):
   - "[primary keyword]"
   - "[alternative 1]"
   - "[alternative 2]"

3. Paste back in this format:
   KEYWORD: [best one]
   SCORE: [number]
   VOLUME: [number]
   COMPETITION: [low/medium/high]
   RELATED: [comma-separated list]
```

**Step 2 - User responds with data**

**Step 3 - Claude incorporates:**
1. Uses primary keyword in title (near beginning)
2. Adds related keywords throughout script
3. Includes in description and tags

### Quick Score Interpretation

| Score | Meaning | Action |
|-------|---------|--------|
| 0-30 | Poor opportunity | Try different angle |
| 30-50 | Below average | Consider alternatives |
| 50-70 | Good opportunity | Proceed with topic |
| 70+ | Excellent | Definitely make this video |

---

## Script Writing Principles

### Adapt Structure to Content

Different topics need different structures:

| Content Type | Natural Structure |
|--------------|-------------------|
| Tutorial | Problem → Solution → Demo → Variations |
| Comparison | Context → Option A → Option B → Verdict |
| Explainer | Hook → Core concept → Examples → Implications |
| News/Reaction | The news → Why it matters → Hot take → What's next |

### Recording Type Markers
- `[FACE CAM]` - Intro, outro, transitions, personal takes
- `[SCREEN RECORDING]` - Demos, walkthroughs, code, UI

### Write for Speaking, Not Reading
- Short sentences (8-12 words)
- `[PAUSE]` for breath points
- `[EMPHASIS]` for energy shifts
- Conversational, not robotic
- No tongue-twisters

### Clip-Worthy Moments
- Write bold, quotable statements that naturally summarize insights
- Make statements self-contained (no "as I mentioned earlier")
- Aim for 3-5 genuinely strong moments per video, not forced markers

---

## Hook Formulas (First 10 Seconds)

1. **Surprising Statistic:** "[X]% of people [do thing wrong]..."
2. **Contrarian Hot Take:** "Everyone tells you to [X]. That's wrong..."
3. **Future Pacing:** "By the end of this, you'll be able to..."
4. **Problem Agitation:** "If you're struggling with [X]..."
5. **Curiosity Gap:** "There's a reason [experts] do this..."

---

## Requirements

This workflow works best with:
- **Claude Code** (Claude's official CLI)
- **Playwright MCP** (for YouTube transcript extraction and YouTube Studio access)
- **vidIQ** (free or paid account for keyword validation)

---

## Getting Started

1. Copy this `.claude/` folder and `CLAUDE.md` to your YouTube project folder
2. Install Playwright MCP in Claude Code
3. Run `/new-youtube-video` to create your first project
4. Or run `/full-video-workflow` with competitor URLs for end-to-end pre-production

---

## License

MIT - Use freely, modify as needed, credit appreciated.
