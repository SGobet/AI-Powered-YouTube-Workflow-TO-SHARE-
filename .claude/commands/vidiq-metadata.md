---
description: Generate YouTube metadata (title, description, tags, hashtags) with vidIQ validation via guided copy-paste workflow
---

# vidIQ Metadata Generation

Generate complete YouTube-ready metadata for your video project with optional vidIQ validation.

## What This Creates

- **metadata.md** with:
  - Optimized title with character count
  - Full description with timestamps
  - Tags (up to 500 characters)
  - Hashtags for description and Shorts
  - Thumbnail brief
  - Pre-upload checklist
  - vidIQ data log

## Workflow

1. I'll identify your video project (or ask for one)
2. Extract keywords and structure from your script
3. Guide you through vidIQ validation (optional):
   - Keyword scores and trends
   - Title optimization
   - Tag suggestions from competitors
4. Generate metadata.md ready for YouTube upload

## vidIQ Data Collection Format

When I ask you to check vidIQ, paste data in this format:

```
KEYWORD: [keyword]
SCORE: [0-100]
VOLUME: [e.g., 12K]
COMPETITION: [Low/Medium/High]
TREND: [Rising/Stable/Declining]
RELATED: [comma-separated list]
```

## Quick Commands

- **"skip"** - Skip any vidIQ step and proceed
- **"generate"** - Auto-generate tags without vidIQ
- **"quick metadata"** - Generate without any vidIQ validation

## Graceful Handling

If vidIQ is unavailable or you skip steps:
- Metadata still generates using script content + best practices
- File is marked with validation status
- Reminder to validate before upload is included

## Output Location

`~/YT/[Project]/01_Script/metadata.md`
