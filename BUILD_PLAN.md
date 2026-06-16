# Build Plan — yt-to-skill

The roadmap from empty repo to a working, tested Claude Code skill.
Each milestone is independently checkable.

---

## Milestone 0 — Foundations ✅

- [x] Repo created, public, MIT license
- [x] README + design spec + this plan
- [ ] `.gitignore` for downloaded videos / frames / transcripts (never commit fetched media)

## Milestone 1 — Fetch (transcript + video)

`scripts/fetch.sh`

- [ ] Take a YouTube URL, validate it
- [ ] Pull transcript with timestamps via `yt-dlp` (`--write-auto-subs --sub-format vtt`)
- [ ] Download lowest-resolution video that still shows the screen clearly
- [ ] Write outputs to a per-run temp dir; print paths as machine-readable lines
- [ ] **Error handling:** missing `yt-dlp` (offer install), private/age-restricted video, no transcript available (signal so the Whisper fallback can kick in)

**Done when:** running it on a known tutorial yields a `.vtt` transcript + an `.mp4`.

## Milestone 2 — Screenshots

`scripts/frames.py`

- [ ] Run `ffmpeg` scene-detection to find shot boundaries
- [ ] Extract one frame per significant scene as PNG, named by timestamp
- [ ] Cap total frames (e.g. ≤ 40) so cost stays bounded; log when capping happens
- [ ] Pair each frame with the transcript text at its timestamp

**Done when:** a folder of timestamped PNGs + a frame↔transcript index exists.

## Milestone 3 — Whisper fallback

- [ ] When Milestone 1 reports "no transcript", transcribe the audio with Whisper
- [ ] Produce a transcript in the same timestamped format the rest of the pipeline expects

**Done when:** a subtitle-less video still produces a usable transcript.

## Milestone 4 — The skill brain (`SKILL.md`)

The instructions that drive Claude through the pipeline.

- [ ] **Understand:** read transcript + frames, classify type (coding / UI / concept), extract the procedure
- [ ] **🛑 Review stop:** present outline (type, name, description, steps) and wait for user confirmation
- [ ] **Build:** generate `SKILL.md` per type, following `writing-skills` conventions
  - coding → executable commands/code
  - UI → step instructions + linked screenshots
  - concept → knowledge/method skill
- [ ] **✅ Test:** validate frontmatter, check the trigger description, sanity-check any commands
- [ ] Place the finished skill (+ its screenshots) in the target skills directory
- [ ] **Error handling:** very long video → chunk the transcript

**Done when:** the skill runs end-to-end on a real URL and emits a valid skill after review.

## Milestone 5 — Verify on real tutorials

- [ ] One **coding** tutorial → executable skill that does the right thing
- [ ] One **UI walkthrough** → readable step skill with correct screenshots
- [ ] *(stretch)* one **concept** tutorial → coherent method skill
- [ ] Fix whatever the runs expose

**Done when:** all three types produce skills a human judges as useful.

## Milestone 6 — Polish

- [ ] Finalize README install + usage instructions
- [ ] Document known limits (paywalled videos, non-English audio, etc.)

---

## Out of scope (for now)

- Web UI / hosted service
- Non-YouTube sources (Vimeo, local files) — possible later
- Auto-publishing generated skills anywhere

## Open questions

- Where exactly should generated skills be written by default? (target skills dir — confirm path)
- Frame cap + scene-detection threshold — tune during Milestone 5
