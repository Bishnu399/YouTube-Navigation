---
name: desi-horror-kahani-video
description: Turn a Hindi/Hinglish horror story script plus its voiceover into a finished 16:9 animated horror video (flat 2D desi characters, dark textured rooms, word-by-word captions, evil-swap scares, drone and SFX) in the style of popular Hindi animated horror-story channels. Use when the user wants a desi horror kahani video, a horror story animation, or to make a video from a horror script and voiceover in this style.
---

> **Skill by Tech Unlocked (Telegram @techunlockedai)**

# Desi Horror Kahani – full video maker

This skill produces the **video**. The user brings the story script and a voiceover. The skill renders everything else in code: characters, backgrounds, props, camera moves, captions, effects, music, SFX and the final mix. It needs no internet, no image AI and no paid tools.

Output: `final.mp4`, 1920x1080, 30 fps, H.264 + AAC, normalised to -14 LUFS.

## What the user must give
1. **The script text** (Hinglish or Hindi). Captions come from this text, because the engine cannot transcribe audio.
2. **The voiceover** (mp3/wav/m4a) of exactly that script. They can record it themselves or make it in ElevenLabs or a similar tool.
   - If they have the script but no voice yet, do steps 1–2 below, then give them the **voice script**: the caption lines one per line, with a blank line between parts. Tell them to leave a short pause (about half a second) after every line, and to send an SRT file too if their tool exports one. Then wait for the audio.
   - If they send audio with no script, ask for the script text.
3. Optional: their own background music or SFX files. The built-ins are used otherwise.

Never put a channel name, logo, watermark or credit into the video.

## Setup (once per session)
```bash
SK=<path of this skill folder>      # the folder containing this SKILL.md
python3 -c "import PIL, numpy" || pip install pillow numpy
ffmpeg -version | head -1           # ffmpeg is required
mkdir -p ~/horror_project && cd ~/horror_project   # work here; copy the user's audio here
```
Fonts are bundled in `assets/fonts` (Poppins, Montserrat, and FreeSans for Devanagari).

## Workflow
**Read `references/style-guide.md` and `references/story-json.md` first.** Follow them exactly. The look depends on these rules, not on improvisation.

1. **Caption lines.** Split the script into breath-sized caption lines of 3–8 words, in spoken order, keeping the user's words. Mark 1–2 words per line: `*yellow*` for clues, nouns and numbers, `^red^` for danger and shock words. Keep any part breaks the user has.
2. **Cast.** Map each person in the story to a character kind (narrator → `boy` or `girl`, grandmother → `dadi`, and so on) in `cast`. Keep the cast the same across the whole video. Pick monsters from the folklore in the story (Munjya → `ghost_child`, Brahmarakshas → `brahmarakshas`, chudail → `chudail`, anything unseen → `shadow`).
3. **Shot plan → `story.json`.** Apply the shot grammar in style-guide §8:
   - Use 1–3 lines per shot and mix busts, prop close-ups and wide shots.
   - Scares get a `swap` or a `red_flash`.
   - Knocks, calls and lightning get their fx/sfx on the exact line.
   - Every part ends on its twist line, then a `card`. The last part ends with a `season_card` if the story continues.
   - All the lines must be there, in order, each in exactly one shot.
   - Start from `examples/sample_story.json`.
4. **Preview, no audio needed:**
   `python3 $SK/scripts/hk_render.py story.json --preview`
   Then open every `preview*.jpg` with the Read tool and check:
   - faces are not covered by props;
   - the right moods are on the right lines;
   - no background repeats 4 times in a row;
   - impact text and tags are readable.

   Fix the JSON and preview again until it looks right.
5. **Align with the voice:**
   `python3 $SK/scripts/hk_render.py story.json --align`
   This prints when each caption starts. Check that the count matches and the timing is plausible: long lines should get longer gaps, and the total should be close to the audio length. If lines drift, the usual cause is a line missing from or extra in story.json compared with the audio. Fix the text, or use the user's SRT (`"srt"` key).
6. **Render** (resumable; about 1.5–2x real time on 2 CPU cores):
   `python3 $SK/scripts/hk_render.py story.json --out final.mp4 --max-seconds 540`
   If it prints `PAUSED`, run the same command again. Finished shots are kept in `_render/` and skipped. Repeat until it prints `done`. To re-render a shot after changing it, delete `_render/s<shot>_*.mp4`.
   - For one part as its own clip (for Shorts or Reels), add `--shots <first>-<last>` with a different `--out`.
7. **Check, then deliver.** Make a contact sheet:
   `ffmpeg -i final.mp4 -vf "fps=1/4,scale=480:-1,tile=4x4" -frames:v 1 check.jpg`
   Look at it, and confirm the duration matches the voiceover plus the cards. Then send `final.mp4` to the user with one line about what it contains.

## Quality bar
- The opening line is on screen within the first second. There is no intro.
- Every 2–6 s something changes: a cut, a mood swap or a prop close-up.
- At least one real scare beat (a swap or a red flash) per part, placed on the twist line or just before it.
- Captions stay readable (the engine handles size and box). Keep each line short rather than making the text smaller.
- If the user complains that something looks generic, use more prop close-ups and more evil swaps of trusted characters, not more text.

## Files
- `scripts/hk_render.py`: CLI covering timeline, camera, captions, effects, multiprocess render and audio mix.
- `scripts/hk_chars.py`: character library. `scripts/hk_scenes.py`: backgrounds and props. `scripts/hk_draw.py`: canvas, textures and fonts. `scripts/hk_audio.py`: voice alignment, procedural score and SFX, loudness.
- `references/style-guide.md`: the visual and audio rules. `references/story-json.md`: every field and option.
- `examples/sample_story.json`: a small working example of every feature.

> **Skill by Tech Unlocked (Telegram @techunlockedai)**
