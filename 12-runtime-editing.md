# Runtime editing

🎬 [Video](VIDEO_12)

![Craters in play](media/12-craters.png)

Add the **Mobile Terrain Runtime Edit** component to a terrain actor, and players can change that terrain in game: craters, sculpting, painting, healing, save and load.

- Works on finite terrains while the game runs. Infinite terrains come in 3.2.
- Edits sit on top of the terrain asset. The asset is never written, so stopping PIE leaves it untouched.
- The GPU does the work. The game never waits for it: the hole shows the next frame and the collision follows a few frames later.
- Changing quality in game keeps every edit.
- Physics props resting on an edited spot wake up when the new collision lands, so they roll into a fresh crater.

## Nodes

| Node | What it does |
|---|---|
| Stamp Crater | A bowl with a rim. Radius, depth, rim height. Many in one frame are fine, they're queued |
| Begin / Add Sculpt Point / End Sculpt Stroke | Raise, Lower, Smooth, Flatten or Noise while the player drags. Strength works like the editor's |
| Paint At Location | One paint dab on a layer |
| Begin / Add Paint Point / End Paint Stroke | Paint a layer while the player drags |
| Restore Area | Heals a circle back to the saved terrain over a fade time |
| Restore All | Heals everything. Fade 0 clears at once |
| Save Edits / Load Edits | Stores only the edited tiles, compressed, in a save slot. Load refuses a save made for another terrain |
| Has Edits, Get Edited Bounds, Is Busy | Queries for your UI |
| On Terrain Edited | Fires with the bounds and the kind of edit once the collision is in, so physics can react |

No terrain reference? **Stamp Crater At Location**, **Paint Terrain At Location** and **Find Editable Terrain At** find the terrain under a point. A grenade only needs to know where it landed.

## Good to know

- End a stroke before **Save Edits**: an open stroke is saved once it ends.
- Edits stay inside the terrain's height range. A crater at the bottom of the range flattens out.
- The first edit can hitch while its shaders warm up. **Warm Up On Begin Play** (on by default) does that at level start.

## Demo

Demo scene 06 Runtime Edit: a crater range with physics balls, and a HUD with four modes (Crater, Sculpt, Paint, Heal). Click the ground to edit, 1-4 switches mode, the wheel sets the brush size.

## Capture

- `12-craters.png`: demo scene 06, craters with balls rolling in.
- `12-modes.gif`: switching Crater, Sculpt, Paint and Heal on the HUD.
- `12-heal.gif`: Save, Restore All, Load.
