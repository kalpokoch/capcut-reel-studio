# Driving CapCut desktop (computer use)

App name for `request_access` / `open_application`: **"Capcut"** (capcut.exe).

## Clicking reliably

- Clicks often fail with "desktop shell is frontmost". Fix: `open_application("Capcut")`, take a
  screenshot, then click (single clicks work better than long batches right after switching).
- If it still fails, ask the user to click once inside CapCut and say so.
- Screenshot coordinates: the frame is 1456x819 at any `scale`; zoom regions use that frame too.
- CapCut updates change the layout - re-screenshot after any update.

## Navigation

- Editor -> home: the X at the top right of the editor window (about 1435,16).
- Home: newest projects first in the Projects row; hover/zoom the names to find the right one.
- Opening a project shows "Interface is being loaded" for ~10 s.
- Timeline ruler: y ~497. Measure the scale from the ruler labels: 0:00 ~x176 and ~38-40 px/s at the
  default zoom (`x = 176 + 38.3 * t`). Click the ruler to move the playhead; Left/Right arrow steps
  one frame. The timecode shows under the player.
- Player area ~ (655,75)-(831,386) for zoom checks.
- Scroll the track area (mouse wheel over it) to find tracks; video/effect/text tracks are stacked
  and some may be scrolled out of view.

## LUT colour grade (adjustment layer)

1. Top tab bar -> Adjustment (may be hidden: click the `>` arrow at the end of the tab bar).
2. Left list -> **LUT** -> "Yours" shows imported LUTs (`TealWarm_Kinetic.cube` is imported already;
   to import another: Import -> type the .cube path in the file dialog).
3. Move the playhead to 0, **drag the LUT card onto an empty part of the timeline** (the LUT dropdown
   on a fresh adjustment layer can be empty, so dragging is the reliable way). It creates "Adjust1"
   (~3 s) and the right panel shows LUT name + Intensity 100.
4. Drag the segment body to the start (it snaps to 0).
5. Stretch: `mouse_move` onto the right edge, `left_mouse_down`, move in steps to the reel end,
   `left_mouse_up` (a plain left_click_drag on the edge often doesn't grab it). Check the total
   duration under the player is unchanged; if it grew, drag the edge back a few px.
6. Intensity 60-80 for a softer look. Put the layer below text tracks if titles must keep exact colours.
7. Other presets: `beatsync\luts\Cinematic.cube`, `GoldenHour`, `MoodyForest`, `CleanPop`, `RedKinetic`
   (import each once). Skip this whole section if the storyboard baked a `grade`.

## Object pop finishing (`pop_layers` shots)

1. Find the small clip on the `subject` track at the shot time and click it.
2. Right panel: Video -> **Remove BG** -> tick **Auto removal** (takes a few seconds).
3. Tick **Stroke** -> pick **Solid Stroke** (downloads once; click again if it didn't apply) ->
   Color white, Size ~18 (type in the number box + Enter).
4. Optional: Mask on that layer to hide the body below the box's top edge (only head/shoulders pop).

## Other panels

- Effects/Transitions/Text animations/Fonts and stroke styles are online resources - need network
  (user's VPN). The builder references them by VectCutAPI enum names, so they download on open.
- Export: top-right Export -> Resolution 1080p, Bit rate Higher, H.264, mp4, frame rate per source.
