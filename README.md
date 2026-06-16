# yt-to-skill

Turn YouTube tutorials into ready-to-use [Claude Code](https://docs.claude.com/en/docs/claude-code) Agent Skills.

Give it a YouTube URL — it watches the video (transcript + screenshots), figures out
what the tutorial teaches, and writes a tested `SKILL.md` you can drop straight into
your skills folder.

> **Status:** 🚧 In development. See [BUILD_PLAN.md](BUILD_PLAN.md) for the roadmap.

## What it does

```
YouTube URL  ──►  transcript + screenshots  ──►  understand  ──►  📝 SKILL.md
```

1. **Fetch** — pulls the transcript (with timestamps) and downloads a low-res copy of the video.
2. **Screenshots** — uses scene detection to grab frames at the moments that matter (not every frame).
3. **Understand** — reads transcript + screenshots, detects the tutorial *type* (coding / UI walkthrough / concept) and extracts the actual procedure.
4. **🛑 Review** — shows you an outline (detected type, skill name, description, steps). You confirm or correct.
5. **Build** — generates a `SKILL.md` matched to the type:
   - **Coding** → real commands & code blocks the agent can execute
   - **UI walkthrough** → step-by-step instructions linking the relevant screenshots
   - **Concept** → a knowledge / method skill
6. **✅ Test** — validates the skill (frontmatter, trigger description, sanity-checks commands) before saving it.

## Why

Great tutorials are locked inside videos. This converts that knowledge into something an
agent can actually *use* — in the same `SKILL.md` format the
[superpowers](https://github.com/obra/superpowers) ecosystem already uses.

## Requirements

- [Claude Code](https://docs.claude.com/en/docs/claude-code)
- [`yt-dlp`](https://github.com/yt-dlp/yt-dlp) — fetches transcript + video (`brew install yt-dlp`)
- [`ffmpeg`](https://ffmpeg.org/) — extracts screenshots (`brew install ffmpeg`)
- `python3`
- *(optional)* [Whisper](https://github.com/openai/whisper) — fallback transcription when a video has no subtitles

## Install

```bash
# clone into your Claude Code skills directory
git clone https://github.com/richtige-business/yt-to-skill.git
```

*(Detailed install + usage instructions land once the build is done — see the plan.)*

## Usage (planned)

```
You:  Use yt-to-skill on https://www.youtube.com/watch?v=...
```

The skill walks you through fetch → review → build → test.

## How it's built

```
yt-to-skill/
├── SKILL.md          # instructions that walk Claude through the 7 steps
├── scripts/
│   ├── fetch.sh      # yt-dlp: transcript + low-res video
│   └── frames.py     # ffmpeg: scene detection + screenshot extraction
├── BUILD_PLAN.md     # the roadmap
└── docs/
    └── design.md     # the full design spec
```

## License

MIT
