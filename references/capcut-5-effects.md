# 5 CapCut-native "upgrade" effects

Source: YouTube tutorial "5 Effects In CapCut That Instantly Upgrade Your Edits!" (Zeven 7, 8:04,
youtu.be/-LdTocMoppA). These are built **inside CapCut** (keyframes, masks, compound clips), not baked
in Python. Use them for title/text moments, stats and intro/outro cards; they suit clean or
"expensive" looks more than the gritty red kinetic style, but #1 and #3 drop into a kinetic reel well.

Common CapCut building blocks used below:
- **Keyframe**: diamond button next to a property (Transform position/scale, mask, corner radius).
- **Ease graph**: right-click a keyframe -> *Show variable speed animation* (keyframe graph) -> pick a
  preset (cubic out / ease in-out). Custom bezier handles allow an overshoot/bounce.
- **Compound clip**: select layers -> right-click -> *Create compound clip* (needed before masks or
  motion blur apply to a whole group).
- 1 frame at 30 fps = 0.033 s; "8 frames" = 0.27 s.

## 1. Apple-style text animation (0:37)

Words drop in one by one with a soft blur, like Apple keynote text.

1. Background: white solid (or white shape). Adjust -> lower brightness slightly so it is off-white.
2. Text: black, font **SF Pro Display Medium** (any clean grotesk works: Inter, Helvetica Neue).
   Type it or use auto-captions.
3. Split into words: duplicate the caption, put each word in its own text layer (press Enter after
   each word in the duplicate, then copy each word out), stack the layers, line them up exactly on the
   original, delete the original.
4. Stagger the word layers a few frames apart on the timeline.
5. Per word: Transform keyframe at the start with **Y = -250** (word sits above), second keyframe
   **~8 frames later** at Y = 0.
6. Keyframe graph -> **cubic out** on Y. For a bounce, add a third keyframe ~5 frames later and pull
   the bezier handles so it overshoots and settles.
7. Animation -> In -> **Blur in, 0.3 s**.
8. Repeat for every word.

Automation: the builder could emit one text segment per word with a Y keyframe pair
(VectCutAPI `add_text` + keyframes) and Blur-in. The ease graph and bounce stay manual.

## 2. Glowing animated outline (2:51)

A glowing coloured line travels around a rounded card holding an image/clip.

1. Background black, fade ~20 (or use a dark clip).
2. Put the image/clip on top; Mask -> **Rectangle**, roundness **~15**.
3. Make a colour-filled copy of the same image (Photoshop/Photopea colour overlay - or generate it:
   see automation). Add it as a layer **below** the card, scaled **+1** so only a thin rim shows.
4. Compound-clip the rim layer. Mask -> **Split**, rotate it, feather **~25**, so only a slice of
   rim is lit.
5. Keyframe the split-mask **rotation** from start to end of the clip so the lit slice sweeps around.
6. Effects -> **Glow** on top.

**Automated:** `"outline": true` on any shot bakes the whole look (rounded card, blurred backdrop,
accent rim with a glowing slice travelling around it) - see effects.md for options. Do it by hand in
CapCut only if the user wants to tweak the sweep live.

## 3. Counting numbers (4:08)

A number rolls up (e.g. 0 -> 100,000) with motion blur.

1. Text with the starting number, **3 frames** long.
2. Duplicate it back to back until ~2 s, editing each copy to a slightly bigger number (ease out so
   the numbers slow near the end). Shortcut: import an **SRT** with one number per 3-frame cue.
3. Select all -> compound clip -> **Motion blur ~50**.

**Automated:** `{"mode": "count", "to": 1200, "suffix": " KM", "label": "ON THE ROAD", "beats": 4}`
writes ~0.1 s number steps easing out, holds the final value, adds CapCut Motion Blur over the roll and
a riser + impact. Add `"clip"`/`"at"` to roll it over footage. Great for recap stats: "1,200 KM",
"16 DAYS", "4 STATES".

## 4. Shape morphing (5:10)

A coloured shape smoothly changes form (square -> circle -> bar), useful as a transition or text plate.

1. Stickers -> Shapes -> **square**; fill solid, gradient or texture.
2. Keyframe Transform (scale/position) and **corner radius** at the start.
3. Later, change the shape: corner radius to max (circle), stretch scale (bar), move it.
4. Ease all keyframes with the graph (ease in-out) so it morphs, not jumps.
5. Text or a clip can sit on top of it; it also works as a **Red Block Transition** alternative in the
   accent colour.

Automation: a solid PNG can be placed with scale keyframes; corner radius exists only in CapCut, so
the morph itself is manual.

## 5. Liquid text (6:06)

A wave of colour rises through bold text.

1. Background: square shape scaled full-screen, deep blue -> compound -> Adjust exposure **-50** ->
   circle mask, reversed (vignette).
2. Text: bold, size ~25, **green fill** (keying colour) with a blue **stroke ~10**.
3. Wave layer: another full-screen square, slightly lighter -> compound -> pen-tool mask drawing a
   wave edge (pen mask is Pro; free alternative: a wave/pen shape from Stickers).
4. Compound the text + background together; place the wave layer **below** that compound.
5. On the top compound: Remove BG -> **Chroma key** the green, so the wave shows through the letters.
6. Keyframe the wave's position upward across the text; add **Glow**.

Automation: none worth it - this is all masks/keys inside CapCut.

## How these fit the storyboard

Counting numbers (`mode: "count"`) and the glowing outline (`outline`) are storyboard keys. For the
other three:
- Build the reel as usual, leave a word-card or `card` slot where the effect goes (right length), and
  note it in the hand-over as a manual CapCut step with the values above.
- If doing it by computer use, screenshot first; follow `capcut-ui.md` for clicking tips.
