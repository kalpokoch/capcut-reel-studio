---
name: capcut-reel-studio
description: CapCut Reel Studio - build beat-synced "kinetic edit" Instagram reels as CapCut desktop projects from the user's own clips, using the companion beatsync toolkit. Covers the whole pipeline - picking shots, beat-synced storyboard JSON, the 14 reference effects (low shutter, red block transition, kinetic title, detail shots, flash transitions, tracking effect, red frame border, invert, red duotone, red letterbox bars, roto silhouette, object pop, red box highlights, match cut) plus word cards, split screen, shake, light leak and grain, 5 CapCut-native tutorial effects (Apple-style word-by-word text, glowing animated outline, counting numbers, shape morphing, liquid text), synthesized sound effects, colour grading (tutorial workflow: S-curve, saturation, temp/tint, filter, HSL, RGB curves; grade presets as LUTs or baked in), CapCut UI finishing steps (LUT layer, Remove BG + stroke), checking frames and export settings. Use whenever the user wants a reel/edit/montage/recap made from their clips in CapCut, wants to copy the style of a reference reel, or wants any of these effects added to a CapCut project.
---

# CapCut Reel Studio

The toolkit lives in a `beatsync` folder in your video workspace, e.g. `<workspace>\beatsync` (Python venv
at `.venv`, run with `.venv\Scripts\python` from that folder). **Each reel is its own project folder next to it:**

```
<workspace>\<project>\     one folder per reel, named after it
  clips\              source videos
  <song>.mp3
  storyboard.json     "song" and "clips" paths are relative to this file
  build\prep\         cut/baked pieces (cache, safe to delete)
  export\             CapCut exports
```

New reel: create the folder (name it after the reel), move the user's clips into `clips\` and the
song beside them, copy `beatsync\templates\storyboard_template.json` to `storyboard.json`, then run
`kinetic_reel.py ..\<project>\storyboard.json`. Keep `beatsync` itself free of project files.
Projects are written straight into CapCut's project list
(`%LOCALAPPDATA%\CapCut\User Data\Projects\com.lveditor.draft\<Name>`)
through the patched VectCutAPI in `beatsync\VectCutAPI` (profile `capcut_98`, local only -
never use a remote server).

| File | Role |
|---|---|
| `kinetic_reel.py` | **Main builder.** Storyboard JSON -> CapCut project. `--dry-run` prints the beat plan + SFX cues. |
| `clip_fx.py` | Effects baked into clip pieces (shutter, duotone, HUD tracking, highlight, roto, pop, pop_layers, outline, dial-follow crop). |
| `make_sfx.py` | Synthesises the SFX kit into `sfx\` (whoosh, swoosh, impact, boom, bass_hit, shutter, pop, glitch, riser, airplane). |
| `make_lut.py` | Colour-grade presets (correction -> look -> basics -> HSL -> RGB curves) written as .cube LUTs in `luts\` (`TealWarm_Kinetic.cube` = the original teal/warm kinetic grade). |
| `grade_preview.py` | Contact sheet: real frames ungraded vs every grade preset, to pick a look. |
| `beatsync.py` | Older auto-cut CLI (`--style plain|kinetic`, `--pin`, `--skip`); also holds shared helpers. |
| `templates\storyboard_template.json` | Starter storyboard. `assets\example_full_storyboard.json` is the most complete example. |

Read `references/effects.md` for every storyboard key, `references/capcut-5-effects.md` for the
keyframe/mask tutorial effects, `references/color-grading.md` for colour grading, `references/capcut-ui.md` before driving
CapCut with computer use, and `assets/example_full_storyboard.json` is a complete 38-shot example storyboard.

## The 14 core effects (from the reference "Effects Breakdown" reel)

These come from the effects-breakdown reel the user shared
(instagram.com/reel/DgH-AfWsoEn - a breakdown of a viral NYC kinetic edit). All 14 are implemented;
use them as the default palette for this style. Storyboard keys in brackets; details in
`references/effects.md`.

| # | Effect | How we do it |
|---|---|---|
| 1 | **Low Shutter** | Smeary motion blur from blending frames (`shutter`); best on 60 fps clips |
| 2 | **Red Block Transition** | Red block grows out of a white frame (`block_in`), or a red bar wipes over the cut (`wipe_in`) |
| 3 | **Kinetic Title** | Big condensed title in the accent colour with Glitch intro + two small labels (`title`) |
| 4 | **Detail Shots** | 1-beat close-up inserts (dials, textures, hands); `zoom` punch-in, `follow_dial` to keep a dial centred |
| 5 | **Flash Transitions** | White flash / washout on the cut (`flash: "white"` / `"wash"`) |
| 6 | **Tracking effect** | HUD of lines, brackets, orbit circle and coordinates following points in the shot (`track`) |
| 7 | **Red Frame Border** | Clip as an inset on a red panel, optional label (`mode: "framed"`) |
| 8 | **Invert Effect** | Negative strobe on the cut (`flash: "negative"`) |
| 9 | **Red Duotone** | Black and white with red mids (`duotone`) |
| 10 | **Red Letterbox Bars** | Thick red bars top and bottom (`letterbox`) |
| 11 | **Roto Silhouette** | Person filled solid white over a red box, with a label (`roto`, `highlight`) |
| 12 | **Object Pop Effect** | Person breaks out over a white-edged box (`pop_layers` + CapCut Remove BG and Stroke; `pop` for a fully baked version) |
| 13 | **Red Box Highlights** | Tracked red box with a place-name tag (`highlight: "PLACE"`; place names from clip GPS) |
| 14 | **Match Cut** | Back-to-back shots with matching shapes or poses, lined up with `scale` / `shift_y` / `focus` |

Extras used alongside them: word cards (`mode: "card"`), split screen (`mode: "split"`), camera
shake (`shake_at`), light leak, film grain, CapCut transitions, synced SFX and the LUT grade.

## 5 CapCut-native effects (tutorial: "5 Effects In CapCut That Instantly Upgrade Your Edits!")

Two are automated (`count`, `outline`); the other three are built by hand inside CapCut with
keyframes, masks and compound clips. Full steps and values are in `references/capcut-5-effects.md`.

| Effect | Core recipe | In the builder |
|---|---|---|
| **Apple-style text** | One layer per word, Y -250 -> 0 over ~8 frames, cubic-out graph, Blur in 0.3 s | Manual (could be per-word text segments + Y keys) |
| **Glowing outline** | Rounded mask (15) card, coloured rim copy +1 below, split mask feather 25 rotated by keyframes, Glow | **`outline: true`** (baked) |
| **Counting numbers** | 3-frame number texts or an SRT, compound, motion blur ~50 | **`mode: "count"`** |
| **Shape morphing** | Shape sticker, keyframe scale + corner radius, eased graph | Manual (corner radius is CapCut-only) |
| **Liquid text** | Green text with blue stroke 10, wave layer below, chroma key the green, keyframe the wave up, Glow | Manual |

## Colour grading (tutorial: "FAST, EASY & FREE! Cinematic Color Grading in CapCut")

Correct first, then grade, and underdo it: 1) luma S-curve, saturation, temperature/tint ->
2) filter/LUT look -> 3) Basic: shadows, highlights, Brilliance -> 4) HSL per colour (sky -> teal,
greens -> yellow) -> 5) RGB curves (red shadows down = teal shadows, blue highlights down = warm highs).
`make_lut.py` encodes these steps as presets: `cinematic`, `golden_hour`, `moody_forest`, `clean_pop`,
`red_kinetic`, `teal_warm_kinetic` (.cube files in `beatsync\luts\`). Preview them on the real clips
with `grade_preview.py`, then bake one with storyboard `"grade": "<preset>"` or add it as a LUT layer
in CapCut - never both. Full manual steps and preset details: `references/color-grading.md`.

## Workflow

1. **Understand the brief.** Song file + start second, target length (20-30 s is typical), accent
   colour (default `#B5121B`), title words, any clips or people to leave out. If a reference reel is
   given (Instagram link), study it in Chrome: draw frames from the `<video>` onto a canvas in a page
   overlay (canvas is not tainted on Instagram), screenshot contact sheets every 0.5 s, and zoom on
   any text. List its techniques and map each one to a storyboard key (see effects.md).
2. **Survey the clips.** For each clip: duration, fps, orientation, and an 8-frame strip
   (`ffmpeg -i clip -vf "fps=8/DUR,scale=-2:240,tile=8x1" -frames:v 1 strip.jpg`; stack strips of the
   same width with `vstack`; Windows ffmpeg has no glob input). Read GPS + date tags for place labels:
   `ffprobe -show_entries format_tags=location,creation_time` (`+lat+lon/`). Note where people/faces
   are, where the subject sits horizontally (for `focus`), and frame rates (phone clips are often
   60 fps - export at 60 then).
3. **Write the storyboard** (`<project>\storyboard.json`). Every shot = clip name fragment + `at` (source
   second) + `beats`. Keep variety: 1-beat cuts for energy, 2-4 beats for hero shots, a word card
   every ~3-4 s, an effect on roughly every 2nd-3rd shot, never the same effect twice in a row.
   Respect exclusions (skip time ranges with people who shouldn't appear - pick `at` values outside
   them). Card/label text must be the user's own words or original phrasing - never song lyrics.
4. **Dry run**: `.venv\Scripts\python kinetic_reel.py ..\<project>\storyboard.json --dry-run` -> check reel
   length, shot times, SFX cues. Adjust beats until the length is right.
5. **Test risky baked effects first** on a 0.9 s piece (prep with `beatsync.prep_segment`, run
   `clip_fx.apply`, grab a frame with ffmpeg, look at it). Roto/pop need a clear person; HUD needs
   texture; `follow_dial` needs a bright round object.
   **Pick the grade** now: `grade_preview.py ..\<project>\storyboard.json`, show the
   sheet, then either set `"grade": "<preset>"` in the storyboard (baked) or plan a LUT layer
   (see color-grading.md).
6. **Build**: `.venv\Scripts\python kinetic_reel.py ..\<project>\storyboard.json` (add `--name X` to override).
   Deploy never overwrites: an existing name gets `_2`. Prefer a new versioned name
   (`Reel_2`, `Reel_3` ...) so earlier versions survive; only delete projects when the user says so,
   and never touch the user's own projects.
7. **Finish in CapCut** (computer use, see capcut-ui.md): add the LUT adjustment layer across the
   whole reel (skip it if `grade` was baked); for `pop_layers` shots run Remove BG -> Auto removal + Stroke on the subject layer.
8. **Verify** by clicking the ruler at each effect's time and zooming the player. Fix by editing the
   storyboard and rebuilding to a new name.
9. **Hand over**: what is where (times), what's manual, export settings, optional caption/hashtags.

## Export settings for Instagram Reels

1080p (clips are prepped at 1080x1920; 4K is just upscaling) - Bit rate **Higher** - H.264 - mp4 -
**60 fps if most source clips are 60 fps** (check with ffprobe), else 30. Remind the user: move the
file to the phone without chat-app compression, enable Instagram "Upload at highest quality", pick a
cover frame where the title is visible, add the song from Instagram's music picker.

## Rules

- Don't reproduce song lyrics on cards or captions; offer original phrasing instead.
- Never delete/overwrite CapCut projects unless the user asked for that specific one.
- Personal data prompts in CapCut (birthday, login) are the user's to fill in.
- CapCut online resources (effects, transitions, fonts, stroke styles, LUT panel) may need the user's
  VPN on; if a panel says "Network error", ask them to connect.
- After an update CapCut's layout can move - always screenshot before clicking.
