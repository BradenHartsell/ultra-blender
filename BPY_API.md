# Blender Python API (`bpy`) Essentials

The agent's primary interface.

## The three namespaces
- **`bpy.data`**: every datablock in the file: `.objects`, `.meshes`, `.materials`, `.images`, `.scenes`, `.collections`, `.node_groups`, `.actions`, `.armatures`. Create via `bpy.data.meshes.new(name)` etc. Durable and context-free: **prefer it**.
- **`bpy.context`**: the current state (`.scene`, `.view_layer`, `.object` (active), `.selected_objects`, `.mode`, `.collection`). Read-mostly; what operators act on.
- **`bpy.ops`**: GUI operators (`bpy.ops.mesh.primitive_cube_add()`, `bpy.ops.object.modifier_add(...)`). Powerful but **context-sensitive** and slower; they act on the current selection/mode. Use only when there's no data-API equivalent.

## Create objects robustly (data API, no ops)
```python
import bpy
mesh = bpy.data.meshes.new("Cube")
obj  = bpy.data.objects.new("Cube", mesh)
bpy.context.collection.objects.link(obj)         # objects must be LINKED to a collection to appear
mesh.from_pydata(verts, edges, faces); mesh.update()   # build geometry from raw lists
```

## Context overrides (the #1 headless gotcha)
In background runs the active area/object may be wrong, so operators fail. Override context temporarily:
```python
with bpy.context.temp_override(object=obj, selected_objects=[obj]):
    bpy.ops.object.shade_smooth()
```
- Modern API is `bpy.context.temp_override(**overrides)` (replaced the old dict-arg form). Common overrides: `area`, `region`, `object`, `active_object`, `selected_objects`, `edit_object`.

## Modes & selection (active ≠ selected)
```python
obj.select_set(True)
bpy.context.view_layer.objects.active = obj      # the ACTIVE object (singular)
bpy.ops.object.mode_set(mode='EDIT')             # 'OBJECT'|'EDIT'|'SCULPT'|'POSE'|'WEIGHT_PAINT'|...
```
- `bpy.context.mode` reports the current mode; many ops only run in a specific one.

## Headless invocation
```bash
blender --background --factory-startup --python build.py            # reproducible: ignores prefs/addons
blender base.blend --background --python build.py -- --count 50      # args after `--`
```
```python
import sys
argv = sys.argv[sys.argv.index("--") + 1:]       # read args passed after `--`
```

## Units, transforms, dependency graph
- 1 unit = 1 metre. **Apply transforms** before export/boolean/sim: `bpy.ops.object.transform_apply(location=True, rotation=True, scale=True)`.
- Evaluated (post-modifier) geometry comes from the depsgraph:
  ```python
  dg = bpy.context.evaluated_depsgraph_get()
  eval_obj = obj.evaluated_get(dg)               # geometry with all modifiers applied
  ```

## Clean slate / save
```python
bpy.ops.wm.read_factory_settings(use_empty=True) # empty, reproducible scene
bpy.ops.wm.save_as_mainfile(filepath="/out/result.blend")
```

## Gotchas
- New objects don't appear until **linked to a collection**.
- `bpy.ops` returns `{'FINISHED'}`/`{'CANCELLED'}` and depends on context, so wrap in `temp_override` for headless reliability.
- Don't hold datablock references across a file reload; they're invalidated.
- Names are unique; Blender appends `.001` on collision. Index `bm.verts`/`mesh.vertices` only after `ensure_lookup_table()` / `mesh.update()`.
