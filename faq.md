# FAQ and limits

**Is it a Landscape replacement?**
For mobile and big worlds, yes. It doesn't import Landscape actors.

**Do I need C++?**
No. Full source is included.

**Nanite?**
No, on purpose. It doesn't fit mobile or runtime edits.

**Can I edit infinite terrains?**
Not yet. Sculpt, paint and splines work on finite terrains.

**Do 1.x or 2.x terrains convert?**
No. 3.0 is a free update but a new format. Keep a copy of your old plugin for old projects.

**Does the plugin make water?**
No. Add your own water to lakes and rivers.

**Foliage?**
Not in 3.0.

**Which platforms?**
Tested on Windows and Android. Mac, Linux and iOS are allowed in the plugin but untested.

## Known limits in 3.0

- Infinite terrains draw the base layer only (runtime Auto Paint is next).
- With Curved Horizon on, other meshes don't bend.
- Spline presets pick their paint layer by name.
