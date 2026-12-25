# Infinite terrains

🎬 [Video](VIDEO_2)

An infinite terrain is the same asset in infinite mode. It holds a recipe (seed, shape, erosion filter) instead of stored tiles, and tiles are generated on the GPU around the player as you move.

![Flight over infinite terrain](media/02-flight.gif)

## Make one

Create Terrain with **Infinite** on. The recipe settings are the same as a finite terrain, without a tile count.

## Settings

| Where | Setting | What it does |
|---|---|---|
| Terrain actor | Stream Range | How far out tiles are generated |
| Project Settings > Mobile > Terrain > Infinite Terrain | Seamless Transition Method | None or Curved Horizon |
| Same | Horizon Drop | How far the ground falls away at the edge (default 300 m) |

![Curved Horizon off and on](media/02-horizon.png)

## What we tested

- 50 km in a straight line on PC and on a Galaxy Note 8: no seams, no repeated tiles, memory flat.
- 4 km walking with a character on streamed collision ([Collision and characters](10-collision-and-characters.md)).
- The same seed gives the same terrain on PC and on the phone.

## Limits in 3.0

- No sculpt, paint or splines on infinite terrains yet.
- Hydraulic, thermal and river simulation are finite only (they need the whole area).
- Infinite terrains draw the base layer only. Runtime Auto Paint is next.
- With Curved Horizon, other meshes don't bend, so far objects can float a little.

## Capture

- `02-flight.gif`: demo scene 01, flying low and fast.
- `02-horizon.png`: the same frame with Curved Horizon off and on.
