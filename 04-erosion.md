# Erosion

🎬 [Video](VIDEO_4)

![Before and after erosion](media/04-before-after.png)

## Under the brush

The **Erosion** sculpt tool erodes only where you paint.

## Whole terrain (Erode palette)

| Button | What it does | Good for |
|---|---|---|
| Run Erosion Filter | Fast fake erosion: gullies and ridges along the slopes | A good first pass, seconds |
| Run Hydraulic Erosion | Water droplets carve and deposit | Realistic channels and fans |
| Run Thermal Erosion | Steep slopes crumble to a stable angle | Scree and softer cliffs |
| Run River Erosion | Water gathers into river channels | Big drainage patterns |

- **Save Erosion Maps** keeps where water flowed and where sediment settled. [Auto Paint](06-auto-paint.md) uses them.
- **Clear Erosion** removes them.
- On splines: **River Erode** and **Lake Erode** ([Splines](07-splines.md)).
- Simulations are finite only. Infinite terrains use the erosion filter from their recipe.

## Capture

- `04-before-after.png`: the same mountain raw, filter, hydraulic, thermal.
- `04-hydraulic.gif`: a hydraulic run from start to finish.
