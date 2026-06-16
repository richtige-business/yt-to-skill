# Design — yt-to-skill

**Date:** 2026-06-16
**Status:** Approved (design phase)

## Goal

A Claude Code skill that converts a YouTube tutorial into a tested `SKILL.md`.
Input: a YouTube URL. Output: a ready-to-use Agent Skill in the user's skills folder.

## Decisions (from brainstorming)

| Question | Decision |
|---|---|
| Output format | Claude Code `SKILL.md` (superpowers-compatible) |
| Content source | Transcript **+** screenshots (combined) |
| Tutorial types | All types — tool detects and adapts |
| Form factor | A Claude Code skill (no server, no API keys) |
| Workflow | Review stop **and** test step |
| Missing transcript | Whisper fallback (transcribe audio), not a hard abort |
| Approach | A — skill orchestrating local helper scripts (`yt-dlp` + `ffmpeg`) |

## Architecture

```
YouTube URL
   │
   ▼
[1 fetch.sh]  yt-dlp → transcript (.vtt, timestamped) + low-res video
   │
   ▼
[2 frames.py] ffmpeg scene-detect → timestamped PNG screenshots + frame↔text index
   │   (3 Whisper fallback if no transcript in step 1)
   ▼
[4 understand]  Claude reads transcript + frames → classify type → extract procedure
   │
   ▼
[5 🛑 REVIEW]   outline shown (type, name, description, steps) → user confirms/edits
   │
   ▼
[6 build]       generate SKILL.md per type (coding / UI / concept), writing-skills conventions
   │
   ▼
[7 ✅ test]     validate frontmatter + trigger + sanity-check commands → place skill
```

## Components

- **`SKILL.md`** — the orchestrator. Walks Claude through steps 1–7, owns the review
  stop and test gate. This is where the type-detection and per-type build logic live as
  instructions.
- **`scripts/fetch.sh`** — thin wrapper over `yt-dlp`. One job: given a URL, produce a
  timestamped transcript and a low-res video, or report exactly why it couldn't.
- **`scripts/frames.py`** — thin wrapper over `ffmpeg`. One job: given a video, produce
  timestamped screenshots at scene boundaries plus an index mapping each frame to the
  transcript text at that moment.

Each piece has one purpose and a clear interface (paths in, paths out), so they can be
tested independently of Claude.

## Type detection → build strategy

| Detected type | Signal | SKILL.md style |
|---|---|---|
| Coding / CLI | code on screen, terminal, commands spoken | executable commands & code blocks |
| UI walkthrough | clicking through an app UI | step instructions linking screenshots |
| Concept / method | mostly talking head, no concrete actions | knowledge / method skill |

When ambiguous, Claude picks the dominant mode and notes it in the review outline so the
user can override.

## Error handling

- **`yt-dlp` missing** → offer one-line install, stop gracefully.
- **No transcript** → Whisper fallback (step 3).
- **Private / age-restricted** → clear message, no silent failure.
- **Very long video** → chunk transcript for the understand step.
- **Too many scenes** → cap frame count, log that capping occurred (no silent truncation).

## Testing

- Unit-ish: run `fetch.sh` and `frames.py` directly on a known URL; check outputs exist.
- End-to-end: run the skill on one coding tutorial and one UI tutorial; a human judges
  whether the produced skill is useful.

## Out of scope

Web UI, non-YouTube sources, auto-publishing generated skills.
