# Getting started: your first terrain

🎬 [Video](VIDEO_1)

1. Enable **Mobile Terrain** in Edit > Plugins and restart.
2. Open the mode: **Modes > Mobile Terrain**.
3. In **Manage**, set up the terrain and press **Create Terrain**.

![The mode palette](media/01-palette.png)

## The palettes

| Palette | What it's for |
|---|---|
| Manage | Create terrains, pick the Layer Definition |
| Sculpt | Height brushes |
| Erode | Erosion brush settings and whole-terrain simulations |
| Paint | Layer painting and Auto Paint |
| Splines | Splines, stamps and their list |

Each section has a small (i) button with help.

## Create Terrain

| Setting | What it does |
|---|---|
| Starting Data | **Flat** (first layer only), **Generated** (mountains you then edit by hand) or **Infinite** (generated around the player, see [Infinite terrains](02-infinite-terrains.md)) |
| Tiles X / Tiles Y | How many tiles across (not for Infinite) |
| Tile Size | Quads per tile side. Bigger tiles = fewer draw calls |
| Sample Spacing | Centimetres between height samples. Smaller = more detail, smaller terrain |
| Height Min / Max | The height range the terrain can ever reach (Flat only) |
| Seed | Same seed, same terrain |
| Shape | Rolling, Ridged or Soft slopes |
| Mountain Size / Height | How wide and how tall the mountains are |
| Roughness | How much small detail the noise adds |
| Run Erosion Filter | Fast erosion at creation: branching gullies and sharp ridges |
| Run River Erosion | Digs a connected river network (Generated only) |
| Layer Definition | The layers to draw with ([Layers and painting](05-layers-and-painting.md)) |
| Folder / Asset Name | Where the terrain asset is saved |

Terrain size = tiles x tile size x sample spacing. Example: 6 x 128 x 150 cm = 1.15 km.

The terrain is an **asset** in the Content Browser. The actor in the level only points to it.

![Created terrain](media/01-created.gif)

## Capture

- `01-palette.png`: the mode open, all palettes visible.
- `01-created.gif`: Create Terrain pressed, terrain appears, fly around once.
