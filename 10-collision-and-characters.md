# Collision and characters

🎬 [Video](VIDEO_10)

![Walking on streamed collision](media/10-walk.png)

| Setting (terrain actor) | What it does |
|---|---|
| Collision Mode | Near Players (default), All Tiles, or None |
| Collision Range | Tiles within this distance of a player get collision (default 200 m). They drop it half a tile further out |
| Collision Profile | The profile every tile uses (default BlockAll) |

- Collision is a normal heightfield, so any Character works.
- In the editor every tile has collision, so placing and tracing work everywhere.
- Blueprint: **Set Collision Range**, **Get Collision Tile Count**, **Reset Collision**.

We tested a 4 km walk at 30 m/s on an infinite terrain: the character never fell through.

## Capture

- `10-walk.png`: demo scene 05, Quinn with the HUD.
- `10-tiles.gif`: walking while the collision tile count changes.
