# Media to record

Everything Mobile Terrain 3.0 needs: GIFs, pictures and videos. Record in the demo project (`PluginsTest/MobileTerrain`, opened in 5.9), scenes 01 to 05, unless a row says otherwise. Real captures only, no AI.

**Where files go.** The docs aren't online yet, so the media stay in this folder for now and move with it when it becomes the `KimsFerdy/MobileTerrainDoc` repo.
- Doc GIFs and pictures go in `media/`, named exactly as below. The doc pages already link those names.
- Gallery finals go in `media/gallery/` and the raw captures in `media/gallery/raw/`. Raw files are kept next to the finals.
- Videos are too big for git. Keep the recordings local, upload them to YouTube, then paste the link over the `VIDEO_n` placeholder in the page and in the last column here.

Tick `[x]` when a file is in place.

## Doc GIFs and pictures

| | File | Page | What to capture |
|---|---|---|---|
| [ ] | hero.png | README | The best wide shot: scene 02 snow peaks at golden hour |
| [ ] | 01-palette.png | Getting started | The mode open, all five palettes visible (Manage, Sculpt, Erode, Paint, Splines) |
| [ ] | 01-created.gif | Getting started | Create Terrain pressed, the terrain appears, fly around it once |
| [ ] | 02-flight.gif | Infinite terrains | Scene 01, flying low and fast |
| [ ] | 02-horizon.png | Infinite terrains | The same frame with Curved Horizon off and on, side by side |
| [ ] | 03-sculpt.gif | Sculpting | Raise a ridge, smooth it, flatten a building pad |
| [ ] | 03-masks.png | Sculpting | The mask picker and a masked stroke |
| [ ] | 04-before-after.png | Erosion | The same mountain four ways: raw, filter, hydraulic, thermal |
| [ ] | 04-hydraulic.gif | Erosion | A hydraulic run from start to finish |
| [ ] | 05-definition.png | Layers and painting | The Layer Definition editor |
| [ ] | 05-paint.gif | Layers and painting | Painting rock onto a slope, then smoothing it |
| [ ] | 06-before-after.png | Auto Paint | One base layer, then soil, rock and snow after one click |
| [ ] | 06-erosion.png | Auto Paint | Close-up of rock in the eroded gullies |
| [ ] | 07-draw.gif | Splines | Draw a river, finish it, River Erode |
| [ ] | 07-river.png | Splines | Scene 03, the river running into the lake |
| [ ] | 07-road.png | Splines | Scene 03, the road along the valley |
| [ ] | 08-stamp.gif | Stamps | A row of craters with Shift held |
| [ ] | 08-image.png | Stamps | An image stamp next to the image it came from |
| [ ] | 09-low-ultra.png | Quality and mobile | Scene 04, Low and Ultra split |
| [ ] | 09-panel.png | Quality and mobile | The quality panel in PIE |
| [ ] | 09-phone.jpg | Quality and mobile | The Note 8 running it (real photo or screen capture) |
| [ ] | 10-walk.png | Collision and characters | Scene 05, Quinn with the HUD |
| [ ] | 10-tiles.gif | Collision and characters | Walking while the collision tile count changes |
| [ ] | 11-export.png | Sharing terrains | The export menu and the `.terrain` file |

## 3.1 additions

Scripted real captures: the demo scene scripts record the PIE window with ffmpeg (`Media/Video/<name>.mp4` in the demo project, kept as the raw), and the GIFs are cut from those. Kims can re-record any of them by hand.

| | File | Page | What to capture |
|---|---|---|---|
| [x] | 12-craters.png | Runtime editing | Scene 06, craters with balls rolling in |
| [x] | 12-modes.gif | Runtime editing | Scene 06, Crater, Sculpt and Paint on the HUD |
| [x] | 12-heal.gif | Runtime editing | Scene 06, Save, Restore All, Load |
| [x] | 13-ruts.png | Terrain Deformer | Scene 07, ruts behind the boulders (close camera) |
| [x] | 13-deformer.gif | Terrain Deformer | Scene 07, boulders rolling down the slope |

## Fab gallery (1920x1080)

Captions and layout are in `FabListing.md` in the plugin repo, Gallery. Several can be built from the doc captures above.

| | File | Title | Source |
|---|---|---|---|
| [ ] | 01-thumbnail.png | Terrain for phones. Worlds without end. | Collage: scene 02 base, scene 03 top view and scene 01 horizon as insets, phone frame with the Note 8 capture |
| [ ] | 02-no-baking.png | No baking. Ever. | Scene 02 wide, no UI |
| [ ] | 03-fly-forever.png | Fly forever. | Scene 01 from Cam_Horizon |
| [ ] | 04-walk-it.png | Walk it, too. | Scene 05 shoulder shot with the HUD (= 10-walk.png) |
| [ ] | 05-sculpt.png | Sculpt like Landscape. | Sculpt palette open, brush ring on a ridge, before/after split |
| [ ] | 06-erosion.png | Erosion in seconds. | Raw, filter, hydraulic panels (from 04-before-after.png) |
| [ ] | 07-river.png | Draw a river. Get a valley. | Scene 03 river, the spline ribbon as a corner inset |
| [ ] | 08-roads.png | Roads that follow the ground. | Scene 03 road (= 07-road.png) |
| [ ] | 09-areas.png | Lakes, plateaus, craters. | Three panels: scene 03 lake, a plateau, a stamp crater |
| [ ] | 10-auto-paint.png | Paint once. It paints itself. | Before/after (= 06-before-after.png) |
| [ ] | 11-rock-gullies.png | Rock where water ran. | Gully close-up (= 06-erosion.png) |
| [ ] | 12-quality.png | Four quality levels. | Scene 04 Low vs Ultra with the panel (= 09-low-ultra.png) |
| [ ] | 13-phone-bench.png | 60 fps on a 2017 phone. | Note 8 capture beside the Hills bench table |
| [ ] | 14-stock-unreal.png | Built like stock Unreal. | Mode palette, Details panel and Project Settings > Mobile > Terrain |
| [ ] | 15-horizon.png | No edge to the world. | Curved Horizon off/on (= 02-horizon.png) |

## Videos

Scripts and shot lists are in `Docs/Videos.md` in the plugin repo. One topic per video; they join into the complete guide.

| | # | Video | Length | Doc page | YouTube |
|---|---|---|---|---|---|
| [ ] | T | Trailer (no voice, music) | 60-90 s | Fab gallery | |
| [ ] | 0 | Introduction to Mobile Terrain 3.0 | ~3 min | README (VIDEO_0) | |
| [ ] | 1 | Getting started: your first terrain | ~4 min | 01 (VIDEO_1) | |
| [ ] | 2 | Infinite terrains | ~4 min | 02 (VIDEO_2) | |
| [ ] | 3 | Sculpting | ~4 min | 03 (VIDEO_3) | |
| [ ] | 4 | Erosion | ~5 min | 04 (VIDEO_4) | |
| [ ] | 5 | Layers and painting | ~4 min | 05 (VIDEO_5) | |
| [ ] | 6 | Auto Paint | ~3 min | 06 (VIDEO_6) | |
| [ ] | 7 | Splines: roads, rivers and lakes | ~6 min | 07 (VIDEO_7) | |
| [ ] | 8 | Stamps | ~3 min | 08 (VIDEO_8) | |
| [ ] | 9 | Quality levels and mobile | ~4 min | 09 (VIDEO_9) | |
| [ ] | 10 | Collision and characters | ~3 min | 10 (VIDEO_10) | |
| [ ] | 11 | Sharing terrains | ~2 min | 11 (VIDEO_11) | |
| [ ] | Full | The complete guide (0 to 11 joined, chapters) | ~45 min | README (VIDEO_FULL) | |
