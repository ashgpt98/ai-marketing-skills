# AI Marketing Skills

A library of **Claude skills** I built and use in client work at a social and content agency. A skill is a folder of instructions (and sometimes scripts) that turns a repeatable marketing task into a one-prompt workflow that anyone on the team can run.

Every skill here came out of a real client job and was then generalised for reuse. All client names and data have been removed.

| Skill | What it does | Time saved |
|---|---|---|
| [`video-funnel-mapper`](skills/video-funnel-mapper) | Reviews 100+ ad videos (frames + transcript via FFmpeg and Whisper) and maps each one to TOFU, MOFU or BOFU, with scores, the best moment to cut, an age segment and Meta/ASCI compliance flags, delivered as an Excel sheet | Days of manual review → about an hour |
| [`youtube-clip-finder`](skills/youtube-clip-finder) | Paste a YouTube link and get ranked, clip-worthy 15–90 s moments for Reels and Shorts, each with a clickable timestamp, hook text and virality score | 1–2 hrs per long video |
| [`brand-blog-writer`](skills/brand-blog-writer) | Writes SEO-ready editorial blogs in a premium label's voice, in 4 format blueprints, with an SEO brief, a QA checklist and a client open-items list. Built from a competitor blog audit | Consistent voice across writers |
| [`system-ar-builder`](skills/system-ar-builder) | Turns a construction-chemicals system PDF into a Web AR pack: scan a printed card and the layered 3D section, with tappable product numbers, rises off it | A sales tool built from an existing brochure |
| [`map-story-animation`](skills/map-story-animation) | Turns a voiceover into a 1920×1080 collage-style map explainer drawn entirely in code (Python, OpenCV, FFmpeg), with no stock footage | A motion-design brief → a rendered video |

## How I use them

- **Claude (claude.ai / Claude Code):** add a skill folder to your skills, then ask in plain English, e.g. *"map these 120 videos to the funnel"*.
- Each skill's instruction file is named after its folder (e.g. `youtube-clip-finder/youtube-clip-finder.md`). It is readable on its own and documents the process a strategist would follow, so it doubles as an SOP.
- **To install a skill in Claude:** rename its `.md` file to `SKILL.md`, because Claude only recognises skill files with that name.

## What this shows

- **Workflow design.** Breaking a fuzzy creative judgement (for example "is this a TOFU video?") into a rubric an AI can apply the same way every time.
- **Brand and compliance guardrails** (Meta ad policy, ASCI, brand do's and don'ts) built into the workflow instead of checked at the end.
- **Team enablement:** the skills are packaged so non-technical teammates can run them.

## Related repos

- [meta-funnel-architect](https://github.com/ashgpt98/meta-funnel-architect): the campaign built from the funnel mapper's output
- [social-radar](https://github.com/ashgpt98/social-radar): an AI-written competitor and trend briefing that refreshes daily
- [ai-marketing-ops-lab](https://github.com/ashgpt98/ai-marketing-ops-lab): agency automations and AI video production
