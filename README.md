# video-redaction

A Claude skill that reviews a video for sensitive content and then redacts it so it can't be undone. It blurs picture areas, bleeps or mutes audio, and checks its own work before handing the file back.

Give Claude a video and say what you want hidden. You can also just ask whether the video is safe to share. Claude goes through the entire video, picture and sound, reports everything that could be sensitive, and waits for your decision. Then it produces a new, redacted copy and verifies it.

## What it does

- **Reviews the whole video before touching anything.** It examines every part of the picture, reads all on-screen text, transcribes the audio with word-level timestamps, and checks the file's tags and subtitles. Then it reports what it found.
- **Writes a clear sensitivity report.** Each finding gets an ID, a time range, its position on screen, a reason and a confidence level. Secrets are never repeated in full. The report also says plainly what it could not review.
- **Redacts only what you choose,** by item ID ("V2 V4 A1") or in plain words ("the licence plates and the swearing").
- **Covers picture areas irreversibly.** The original pixels are deleted and replaced with a frosted patch built only from the surrounding picture, or with a solid box. No blur or mosaic is used, because those can be partly reversed.
- **Replaces audio, not masks it.** Each redacted moment becomes silence or a pure 1 kHz tone. The original samples are deleted, not mixed under a beep.
- **Follows moving content.** Moving targets are tracked frame by frame, and covers on scrolling screen recordings follow the page.
- **Proves the result.** For every covered frame, it checks that the hidden area matches the synthetic patch. It also confirms the patch is unchanged when the hidden pixels are replaced with random noise. Each bleep must contain nothing but the tone, and all file metadata must be stripped. Finally, Claude reads the finished video again to confirm nothing leaked.
- **Never modifies your original file.** The redacted copy is always a new file.

## Example

> **You:** Here's my video. Censor the profanity in the interview clip, the licence plates in the car clips, and the credit card details in the screen recording.
>
> **Claude:** *(reviews the full video, reports 8 picture items and 4 sound items, including an email address and street address you hadn't mentioned, and asks you to confirm)*
>
> **You:** Just the ones I listed.
>
> **Claude:** *(redacts A1, A2, V2, V4 and V7, verifies all 1,216 covered frames and both bleeps, and delivers the new file)*

## Installation

The zip contains one folder, `video-redaction/`, with a single `SKILL.md` file. The helper tool (`vr.py`) is embedded inside `SKILL.md`, and Claude extracts it when the skill runs.

**Claude app (claude.ai or desktop):** upload the zip in the Skills section of Claude's settings. Your plan and organisation settings must allow custom skills.

**Claude Code:** unzip into your skills folder:

```bash
unzip video-redaction.zip -d ~/.claude/skills/
```

## Requirements

The skill runs in Claude's code environment.

| Tool | Needed for | Required? |
|---|---|---|
| `ffmpeg` and `ffprobe` | reading and writing video and audio | yes |
| Python 3 with `numpy` and `opencv-python` | frame analysis, covers, tracking, verification | yes |
| `tesseract` | reading on-screen text | recommended |
| `faster-whisper` (or `openai-whisper`) | transcribing speech, so the audio can be reviewed | recommended |

Without a speech recogniser, the audio cannot be reviewed. The skill says so in its report and asks you for the times to mute. Without `tesseract`, on-screen text is found only by Claude viewing the frames.

## How it works

1. **Probe:** reads streams, tags, chapters and subtitles.
2. **Scan:** decodes the entire video at 4 frames per second and saves every distinct view as timestamped contact sheets. Claude looks through all of them, zooming into anything small.
3. **OCR and transcript:** extracts on-screen text with positions, and speech with word timings. It flags emails, phone numbers, card numbers, keys, addresses and similar patterns.
4. **Report and confirm:** presents findings and waits for your answer. The render step refuses to run until your confirmation is recorded in the plan.
5. **Plan and preview:** builds a redaction plan with exact boxes and times, adding safety margins, and draws the planned boxes on the original frames for checking.
6. **Render:** writes a new H.264/AAC MP4 with the covers and audio replacements applied. Tags, chapters, subtitles, data streams and cover art are all dropped.
7. **Verify:** runs mechanical checks, a visual review of before, during and after frames for every item, and a second text and audio pass over the output.

## Limitations

- A review can miss things, especially tiny, blurry, reflected or very brief content. The report says what was and wasn't covered. Always watch the result once before sharing.
- Redaction hides what's under the cover. A voice, clothing or surroundings can still identify someone.
- Output is 8-bit SDR at a constant frame rate. HDR or 10-bit sources may look different.
- Subtitle tracks are removed, not edited.
- The frosted cover looks like a soft blur, but it is not a true blur. That trade-off is what makes it impossible to reverse.

## Privacy

During a run, Claude's working folder holds unredacted frames, audio and transcripts. They stay in that session's environment and are never sent anywhere. At the end, the skill offers to delete them.
