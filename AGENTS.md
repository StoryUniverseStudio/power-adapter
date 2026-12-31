# Power adapter: notes for AI agents

One adjustable laptop power adapter for Blender: a black brick with a socket at one end and a lead at the other. `README.md` explains it to people.

**Read the [shared guide](https://github.com/StoryUniverseStudio/asset-format/blob/main/AGENT_GUIDE.md) first.** It covers getting, linking, changing and releasing any of our assets. This file covers only what is special about this one.

## Files

| File | What it is |
|---|---|
| `Power adapter.blend` | One adjustable object |
| `asset.json` | The version. [Format](https://github.com/StoryUniverseStudio/asset-format) |

## Use it from Python

```python
import bpy

with bpy.data.libraries.load("Power adapter.blend", link=False) as (src, dst):
    dst.objects = ["Power adapter"]
adapter = dst.objects[0]
bpy.context.scene.collection.objects.link(adapter)

modifier = adapter.modifiers["Power adapter"]
ids = {s.name: s.identifier for s in modifier.node_group.interface.items_tree if s.item_type == "SOCKET" and s.in_out == "INPUT"}
getattr(modifier.properties.inputs, ids["Lead"]).value = 0.0
adapter.update_tag()
```

## What to rely on

- **Origin:** under the middle. The socket is towards -X and the lead leaves towards +X, half way up.
- **Material slots:** `Case`, `Socket`, `Light`, `Metal`. **UVs:** `UVMap`, in metres. **Attributes:** `wear`, on points, 0 to 1.
- Units are metres.

## Known traps

- **The loose lead lies on a flat floor.** To take it up to a laptop, set Lead to 0 and use [Power cord](https://github.com/StoryUniverseStudio/power-cord), with Start on `Round plug` and Plug on `None`.
- **The mains cord is separate:** [Power cord](https://github.com/StoryUniverseStudio/power-cord), with Start on `Appliance`.

## Change it

The script is `power-adapter/make.py` in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring). Change it there, make the Blender file again with its `build.py`, then follow the shared guide. Common sizes are `presets` in `asset.json`. Render both ends close up, at all three detail levels.
