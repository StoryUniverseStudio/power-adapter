# Power adapter: notes for AI agents

One adjustable laptop power adapter for Blender: a black brick with a socket at one end and a lead at the other. `README.md` explains it to people. This file covers what you need to use or change it.

## Files

| File | What it is |
|---|---|
| `Power adapter.blend` | One adjustable object |
| `Power adapter - *.blend` | The ready-made ones, as plain meshes |
| `source/power_adapter.py` | The node group. **This is the master** |
| `source/build.py` | The ready-made list, and rebuilds every `.blend` here |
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

- **Ready-made objects:** `Adapter`, `Adapter without lead`.
- **Origin:** under the middle. The socket is towards -X and the lead leaves towards +X, half way up.
- **Material slots:** `Case`, `Socket`, `Light`, `Metal`. **UVs:** `UVMap`, in metres. **Attributes:** `wear`, on points, 0 to 1.
- Units are metres.

## Known traps

- **Objects in the shared files sit in a row,** so set the location after appending.
- **The loose lead lies on a flat floor.** To take it up to a laptop, set Lead to 0 and use [Power cord](https://github.com/StoryUniverseStudio/power-cord), with Start on `Round plug` and Plug on `None`.
- **The mains cord is separate:** [Power cord](https://github.com/StoryUniverseStudio/power-cord), with Start on `Appliance`.

## Change it

1. Edit `source/power_adapter.py`, or `READY_MADE` in `source/build.py`. New settings go last.
2. Run `blender -b --factory-startup --python-exit-code 1 -P source/build.py`. It stops if any surface has gaps.
3. Render both ends close up.
4. Keep object names, setting names and origins the same, because other models depend on them. If one has to change, make it a new major version.

## Rules for changes

- Keep everything CC0. Only add textures or models that are CC0 themselves, and link each one in the readme.
- Say in the readme that AI was used, and name the model.
- Don't put personal details, private project names or folder paths in any file. Blender writes your folder path into every `.blend` it saves, so search the uncompressed file for it before committing.
- Keep each file under 100 MB, which is GitHub's limit.
- Add a line to **Versions** in the readme, change `version` in `asset.json`, and tag the release to match.
- Keep the rest of `asset.json` true. After a rebuild, set each dependency to the version you built with. If you add or remove a texture, change `sources`.
