# Colour grading

Source: YouTube "FAST, EASY & FREE! Cinematic Color Grading in CapCut" (Joris Hermans, 10:00,
youtu.be/TMnBLZy3WFg), all done in free CapCut. The workflow is: **correct first, then grade**, and
always underdo rather than overdo it ("naturally unnatural").

## The tutorial workflow (manual, in CapCut)

Turn on scopes first: the three-line menu on the player -> Color oscilloscope -> Show (waveform +
vectorscope). Select the clip (or an adjustment layer for the whole reel) -> **Adjustment**.

**1. Correction** (makes the footage look normal; essential for LOG footage, light-touch for phone clips)
- *Curves -> Luma (white curve):* click anchor points and drag an **S-curve** - shadows down, highlights
  up, midtones spread. Watch the waveform: expand it top and bottom but don't clip (a flat line at the top
  = blown highlights; pull the top of the curve back). Bottom of the curve = shadows, middle = mids,
  top = highlights.
- *Basic -> Saturation:* raise it (LOG needs a lot; phone footage little or none).
- *Basic -> Temperature / Tint:* too warm or cold -> temperature; too green or magenta -> tint.

**2. Filter (the look):** Filters -> pick one and drag it onto the timeline over the clips. It does not
need to be perfect; it's the starting point. (A LUT does the same job; see below.)

**3. Back to Basic:** retune temperature/tint, contrast, **Shadows / Highlights**, and **Brilliance**
(raises the midtones so the image pops and feels brighter). Sliders are easier than curves, with less
control.

**4. HSL:** pick a colour dot, then change its hue / saturation / lightness. Examples: blue sky that
reads purplish -> select blue, drag hue toward teal; greens -> push toward yellow, or darken / desaturate.

**5. RGB curves** (each affects one channel; bottom = shadows, middle = mids, top = highlights):
- Teal shadows: **red** curve, pull the bottom part down (removes red -> adds cyan).
- Yellow/warm highlights: **blue** curve, pull the top part down (removes blue -> adds yellow).
- Add extra anchor points to pin the rest of the curve, or the whole channel shifts.
- Be careful - there is a thin line between a great look and a horrible one.

Practise on sunny, cloudy, beach and forest footage; the same settings behave differently on each.

## How we automate it

`beatsync\make_lut.py` encodes exactly these five steps (S-curve/curve, saturation, temp/tint ->
split-tone/fade "filter" -> brilliance/vibrance -> HSL per colour band -> RGB channel curves) as
presets and writes them as .cube LUTs.

| Preset | Look | Use for |
|---|---|---|
| `teal_warm_kinetic` | teal shadows, warm highlights, punchy (`luts\TealWarm_Kinetic.cube` = this at x1.8, the original kinetic look) | kinetic travel edits |
| `cinematic` | the tutorial's look: S-curve, warm whites, teal sky, yellow-green foliage, red-curve teal shadows, blue-curve yellow highs | most travel/vlog footage |
| `golden_hour` | warm glow, soft contrast, orange sky and skin | sunsets, evenings |
| `moody_forest` | dark, desaturated olive greens, cool shadows | forests, rain, mountains, overcast |
| `clean_pop` | bright, vivid, brilliance + vibrance | daytime city, beach |
| `red_kinetic` | muted everything except reds, hard contrast | red-accent kinetic style |

```
.venv\Scripts\python make_lut.py --list
.venv\Scripts\python grade_preview.py ..\<project>\storyboard.json        # contact sheet: ungraded + every preset
.venv\Scripts\python grade_preview.py ..\<project>\storyboard.json --presets cinematic,golden_hour --strength 0.8
.venv\Scripts\python make_lut.py --all                                      # (re)write luts\<Preset>.cube
.venv\Scripts\python make_lut.py luts\Cinematic_x0.7.cube --preset cinematic --strength 0.7
```

**Always run `grade_preview.py` first** and show the user the sheet (it is written next to the
storyboard as `grade_preview.jpg`); let them pick a preset and strength. A new look = a new dict in
`PRESETS` using the same keys (contrast, curve, saturation, vibrance, temp, tint, brilliance, fade,
split, hsl, rgb). Sanity rules: keep the RGB curve moves under ~0.04 and hue shifts under ~25 degrees,
and check skin tones and sky on the sheet.

### Two ways to apply it

1. **Baked by the builder** - storyboard `"grade": "cinematic"` or
   `"grade": {"preset": "cinematic", "strength": 0.8}`. Every clip piece is graded with ffmpeg lut3d
   (cached as `*_g<preset><strength>.mp4`); red panels, cards and text stay exact. No CapCut step,
   but intensity can't be changed in CapCut afterwards (rebuild instead).
2. **LUT adjustment layer in CapCut** - leave `grade` out, import `luts\<Preset>.cube`
   (Adjustment -> LUT -> Import) and lay it over the reel (see capcut-ui.md). Intensity is adjustable
   live; put it below text tracks so titles keep exact colours.

Don't do both (double grade). After grading, a per-clip touch-up in CapCut (Basic -> temperature /
exposure on a clip that stands out) is still normal: shots from different times of day rarely match
from one LUT.
