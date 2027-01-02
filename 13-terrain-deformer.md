# Terrain Deformer

🎬 [Video](VIDEO_13)

![Boulders leaving ruts](media/13-ruts.png)

Add the **Mobile Terrain Deformer** component to anything that moves, like a boulder, a crate, a cart or a character. While it moves, it presses tracks into the terrain under it. When it stops, it stops pressing. You don't have to wait for physics to put it to sleep. When it lands after a fall or a bounce, it presses a dent where it hits, so debris thrown by an explosion leaves marks even on flat ground.

- The terrain needs a **Mobile Terrain Runtime Edit** component (see [Runtime editing](12-runtime-editing.md)). It's the same edit overlay, so save, load and Restore work on tracks too.
- The ground only goes down. Pressing the same spot twice does nothing more, so it's safe to run every frame.
- Ruts get deeper with every pass, down to **Max Depth** below the original ground.
- Every deformer on a terrain is batched into one edit a few times a second.

![Boulders rolling down a slope](media/13-deformer.gif)

## Settings

| Setting | What it does |
|---|---|
| Min Speed | Below this speed (cm/s) nothing is pressed. A boulder settling in place leaves the ground alone |
| Full Speed | The speed where the dent reaches full Depth. Slower than that, it presses from a quarter depth up to full |
| Depth | How deep one pass presses at Full Speed |
| Max Depth | Deepest a rut gets below the original ground |
| Radius | Dent radius. 0 takes it from the actor's bounds. Keep it at least about 1.5 times the terrain's sample spacing, or the dent is too small to show |
| Trace Points, Point Spacing | Tracks side by side: 1 for a ball, 2 or more for a cart |
| Contact Distance | How close to the ground it has to be. Higher counts as in the air and presses nothing |
| Paint Layer, Paint Strength | Paints a layer along the track, like mud in a rut. -1 paints nothing |
| Impact Press | Presses a dent where it lands. On by default |
| Impact Min Speed | How hard it has to land to dent (cm/s). Rolling and settling stay below it. Rolling off a steep slope onto flat ground can count as a landing, more often at low frame rates |
| Impact Depth | How deep a landing at Full Speed presses. 0 uses Depth. Softer landings press from a quarter depth up to full |

**Is Deforming** and **Get Speed** tell your Blueprint when it's pressing, and **Is Impact** when a landing just pressed, for dust and thuds.

## Press Terrain

The component calls **Press Terrain** on the Runtime Edit component for you. Call it yourself for anything that isn't an actor, like footprints from a bone position or a tank tread point. It takes a location, radius, depth, max depth and an optional paint layer, and it's safe to call every frame.

## Good to know

- **Press Interval** (Project Settings > Mobile > Terrain, per quality level) sets how often presses are sent: 0.5 s on Low and Medium, 0.2 s on High and Ultra. Each send rewrites the terrain textures, which is costly on phones, so longer means fewer hitches but ruts that appear later. `Mobile.Terrain.RuntimeEdit.PressInterval` overrides it for every level.
- A dent smaller than the terrain's sample spacing won't show. Use a finer terrain or a bigger radius.
- A physics ball has no rolling resistance, so it rolls away on the slightest tilt and keeps pressing once it's past Min Speed. Give anything meant to stay put some Angular Damping.
- It works on finite terrains, like the rest of runtime editing. Infinite terrains come in 3.2.

## Demo

Demo scene 07 Deformer: boulders roll down a mountain and leave ruts with soil painted in. Click the ground to drop another boulder, the mouse wheel sets the Strength (10-300 cm) and H heals the ground.

## Capture

- `13-ruts.png`: demo scene 07, ruts behind the boulders (close camera).
- `13-deformer.gif`: demo scene 07, boulders rolling down the slope from the start.
