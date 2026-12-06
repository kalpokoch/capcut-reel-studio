# Effect catalogue (storyboard keys)

Storyboard top level:

```json
{
  "name": "ProjectName", "song": "../../song.mp3", "song_start": 43.0,
  "color": "#B5121B", "font": "Roboto_BlkCn",
  "title": {"text": "BIG TITLE", "left": "YEAR", "right": "SMALL LINE", "shots": 3},
  "grain": true, "sfx": true, "end_card_beats": 2,
  "shots": [ ... ]
}
```

- `song` is relative to the storyboard file. Beats are detected with librosa (percussive, low-freq
  weighted, snapped to onsets); the first shot always starts at 0.
- `title`: big CapCut text in the accent colour with the **Glitch** intro over the first `shots`
  shots, plus two small white labels (left above, right below).
- `grain`: CapCut `Noise_2` effect over everything until the end card.
- `grade`: colour-grade preset baked into every clip piece (`"cinematic"`, `"golden_hour"`, `"moody_forest"`,
  `"clean_pop"`, `"red_kinetic"`, `"teal_warm_kinetic"`, or `{"preset": ..., "strength": 0.8}`); see color-grading.md.
- `end_card_beats`: solid accent-colour card at the end.
- `sfx`: auto-place the synthesized sounds (see bottom).
- `font`: a CapCut `Font_type` name (Roboto_BlkCn = condensed black, kinetic look).

Every shot: `clip` (unique part of the file name), `at` (source second), `beats`.

## Layout modes (`mode`)

| mode | look | notes |
|---|---|---|
| `fill` (default) | clip fills 9:16 | landscape clips are centre-cropped; use `focus` |
| `framed` | clip at 0.88 scale on a red panel (Red Frame Border) | `label` puts small text under it and lifts the inset |
| `card` | red card with a big white word, **Pop_Up** intro | `text`; short words, original wording |
| `split` | two clips stacked with a red divider (ffmpeg vstack) | `clip2`, `at2`; `label` gets a red tag across the middle |
| `count` | rolling number (Counting Numbers tutorial): ~3-frame text steps easing out from `from` (default 0) to `to`, last value held; Motion Blur over the roll | on the red panel, or over `clip`/`at` if given (numbers get a dark outline, label a red tag). Options `prefix`, `suffix` (e.g. `" KM"`), `decimals`, `label`, `roll` (share of the shot spent rolling, default 0.7), `blur` (default on for the panel only). Give it 3-4 beats. Example: `{"mode": "count", "to": 1200, "suffix": " KM", "label": "ON THE ROAD", "beats": 4}` |

## CapCut-layer effects (built as tracks, no baking)

| key | reference name | what it does |
|---|---|---|
| `zoom: true` | punch-in | uniform_scale keyframes x1.12 over the shot |
| `focus: 0-1` | reframing | horizontal spot kept when filling (landscape sources) |
| `flash: "white"` | Flash Transition | white image, alpha 1->0 over 0.1 s |
| `flash: "wash"` | washout | white alpha 0.7->0 over 0.3 s |
| `flash: "negative"` | Invert Effect | CapCut `Negative_Strobe` for 0.15 s |
| `wipe_in: true` | Red Block (wipe) | red bar slides down over the cut and away (position_y 2->0->-2, 0.18 s each) |
| `block_in: true` | Red Block Transition | white frame with a red block that scales 0.6->4.5 in 0.2 s, filling the screen |
| `letterbox: true` | Red Letterbox Bars | red bars (580 px) top and bottom; landscape clips shown at 1.25 so more width shows |
| `transition: "Woosh"` | | CapCut transition on the cut after the shot. Non-overlapping ones keep beat sync: `Woosh`, `Pull_in`, `Vertical_Blur`, `Flash` |
| `shake_at: s` | | CapCut `Camera_Shake` for 0.5 s starting s seconds into the shot |
| `light_leak: true` | | CapCut `Light_leak` effect over the shot |
| `scale`, `shift_y` | Match Cut framing | extra zoom (x fill) and vertical shift (half-canvas units, + = up) to line shapes up across a cut |

## Baked effects (clip_fx.py, output is an upright 1080x1920 piece)

Any of these makes the piece go through Python; framing options: `focus`, `focus_y` (0-1),
`crop_zoom` (>1 zooms in), `follow_dial: true` (crop follows the brightest circle each frame -
speedometers, clocks), `track_region: [x0,y0,x1,y1]` (fractions where tracking points are searched).

| key | reference name | how |
|---|---|---|
| `shutter: true` | Low Shutter | each frame blended with the previous 4 (weighted) - best on 60 fps motion |
| `duotone: true` | Red Duotone | grayscale + CLAHE mapped black -> accent -> warm white |
| `track: true` | Tracking effect | 5 Lucas-Kanade points: thin lines, square brackets, orbit circle + arc, crosshair, tiny coordinates, small red square |
| `highlight: "PLACE"` | Red Box Highlights | same tracking, plus a red box following the main point with a red label tag. Use GPS-derived place names |
| `roto: true` | Roto Silhouette | MediaPipe person mask (model 1), filled white over a red box; `highlight` adds a label |
| `pop: true` | Object Pop (baked) | red bg, shot inside a white-edged box, MediaPipe cut-out over the top edge. Works but rough edges |
| `pop_layers: true` | Object Pop (best) | bakes base (red bg + box, top edge across the chest) and a brightened `_subject.mp4`; builder puts the subject on track `subject` above. **Then in CapCut: Remove BG -> Auto removal + Stroke (Solid, white, ~18).** Use `crop_zoom` ~1.8 so the person is big |

| `outline: true` | Glowing outline (tutorial effect) | clip shrunk to a rounded card (80 %) on a blurred, darkened copy of itself; an accent-colour rim glows with a bright slice travelling once around it. Object form: `{"inset": 0.8, "radius": 60, "rim": 9, "turns": 1.0, "bg": "blur" or "black", "color": "#hex"}`. Bakes ~0.4 s per frame, so keep it to hero shots of 2-3 beats |

Match Cut is editorial: place two shots with matching shape/position back to back (round lotus ->
round speedometer, seated person day -> seated person night), use `scale`/`shift_y`/`focus` to line
them up, and don't put a card between them.

Detail shots: close-ups (dials, textures, hands) as 1-beat inserts.

## Sound effects (`"sfx": true`)

Placed automatically from events (peak-aligned): title -> glitch; card -> impact; split -> pop;
wipe_in -> whoosh; transition / block_in -> swoosh; white flash -> shutter; negative -> glitch;
shake_at -> bass_hit; roto -> bass_hit; pop / pop_layers -> pop; count -> riser under the roll + impact
when the number lands; end card -> boom (trimmed).
Per shot: `"sfx": ["riser"]` (riser ending on this cut), `"sfx": ["airplane"]`, `"sfx_volume": 0.7`.
Volumes 0.25-0.55 under the song; tracks `sfx_1..n` assigned without overlaps.
Regenerate the kit with `python make_sfx.py`.

## Ideas that fit the style but aren't automated

Speed ramps (CapCut Speed -> Curve), lyric-free kinetic typography per word, map/route animations,
shape masks with Mask tab, film burn overlays.
