# Splines: roads, rivers and lakes

🎬 [Video](VIDEO_7)

![River into a lake](media/07-river.png)

## Tools

| Tool | How |
|---|---|
| Draw | Click to add points. Enter finishes, Backspace removes the last point, Esc cancels |
| Select | Click a spline's ribbon or icon, drag its points. The scale handle sets the width |
| Stamp | See [Stamps](08-stamps.md) |

## Presets

| Preset | Kind | What it does |
|---|---|---|
| Road | Line | Cuts a smooth road that follows the ground, with a slope limit |
| Ramp | Line | A slope between two heights |
| River | Line | A channel. Use River Erode to carve it |
| Wall | Line | Raises a ridge |
| Path | Line | A narrow track that follows the ground |
| Lake | Area | A basin, the water level at the lowest shore point. Lake Erode shapes it |
| Plateau | Area | Flattens an area up |
| Pit | Area | Sinks an area |

Per spline: width, height mode, falloff curve and **paint layer**. The list lets you rename, reorder, hide and lock splines. **Make Spline Handle** gives you an actor to edit it from outside the mode.

## Tips

- Presets pick their paint layer by name (Gravel, Sand, Dirt, Mud...). If your layers are named differently, set the layer yourself.
- A Road across a deep valley fills it like a dam (its slope limit). Run roads along valleys, or use a Ramp.
- The plugin has no water. Put your own water plane in a lake (the demo uses a flat plane).

## Capture

- `07-draw.gif`: draw a river, finish, River Erode.
- `07-river.png`: demo scene 03, river into the lake.
- `07-road.png`: demo scene 03, road along the valley.
