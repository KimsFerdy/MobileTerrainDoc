# Layers and painting

🎬 [Video](VIDEO_5)

![Painting layers](media/05-paint.gif)

## Layer Definition

A **Layer Definition** asset lists your layers and their textures. One definition can be used by many terrains.

1. Manage > **Create Layer Definition** (or right-click in the Content Browser).
2. **Edit Layers**: add layers, set textures and tiling.
3. Assign it to the terrain, then **Add Weight Layers**.
4. After changing textures, **Rebuild Layer Textures**.

## Paint tools

| Tool | What it does |
|---|---|
| Paint | Paints the selected layer. Shift erases back to the layers under it |
| Smooth | Softens the layer's edges |
| Flatten | Evens the layer out to its strength where the stroke starts |
| Noise | Breaks the layer up with noise. Shift flips the pattern |
| Auto | Applies the [Auto Paint](06-auto-paint.md) rules under the brush |

Layers can be locked and hidden from the layer list.

## Capture

- `05-definition.png`: the Layer Definition editor.
- `05-paint.gif`: painting rock onto a slope, then smoothing.
