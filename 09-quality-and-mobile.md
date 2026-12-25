# Quality levels and mobile

🎬 [Video](VIDEO_9)

![Low vs Ultra](media/09-low-ultra.png)

## Levels

| Level | Use |
|---|---|
| Low | Old and low-end phones |
| Medium | Most phones |
| High | Recent phones, low-end PC |
| Ultra | PC and consoles |

Lower levels draw fewer layers per pixel, use a cheaper blend, fewer vertices and shorter LOD distances. Defaults and per-device picks are in **Project Settings > Mobile > Terrain**.

## Blueprint

| Node | What it does |
|---|---|
| Set Terrain Quality | Switch the level at runtime (optionally save it) |
| Reset Terrain Quality | Back to the device's default |
| Get Terrain Quality | The current level |

Demo scene 04 has a ready-made quality panel.

## On a real phone

Galaxy Note 8 (2017, Adreno 540, GLES, native resolution), our Hills bench:

| Level | Fly fps | Walk fps | Terrain GPU |
|---|---|---|---|
| Low | 59.9 | 59.7 | 2.5-2.8 ms |
| Medium | 59.5 | 59.7 | 2.7-3.4 ms |

Tip: `r.AllowStaticLighting=False` (needs a shader recook) was one of the biggest GPU cuts in our tests.

## Capture

- `09-low-ultra.png`: demo scene 04, Low and Ultra split.
- `09-panel.png`: the quality panel in PIE.
- `09-phone.jpg`: the Note 8 running it (a real photo or capture).
