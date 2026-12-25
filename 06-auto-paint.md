# Auto Paint

🎬 [Video](VIDEO_6)

Each layer can have an Auto Paint rule. Auto Paint then paints every layer toward what its rule asks for.

![One click Auto Paint](media/06-before-after.png)

| Rule | Example |
|---|---|
| Height | Snow above 1,200 m |
| Slope | Rock on slopes over 35 degrees |
| Erosion | Rock where water flowed, soil where sediment settled (needs [saved erosion maps](04-erosion.md)) |

- **Apply to Whole Terrain** paints everything at once.
- The **Auto** paint tool applies the rules only under the brush.
- Spline paint goes on top.
- Infinite terrains don't run Auto Paint yet.

## Capture

- `06-before-after.png`: one base layer, then soil, rock and snow.
- `06-erosion.png`: close-up of rock in eroded gullies.
