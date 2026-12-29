# Blender 4.5 to 5.x

This skill is written for 4.5 LTS. These are the changes most likely to break a script, from the official [5.0 Python API](https://developer.blender.org/docs/release_notes/5.0/python_api/) and [5.0 compositor](https://developer.blender.org/docs/release_notes/5.0/compositor/) release notes, read in December 2026. The 5.x code here has not been run. Check the notes for your version.

| 4.5 | 5.0 and later |
|---|---|
| Engine `'BLENDER_EEVEE_NEXT'` | `'BLENDER_EEVEE'` |
| `scene.use_nodes = True`, then `scene.node_tree` | Make a `CompositorNodeTree` and assign it to `scene.compositing_node_group` |
| `CompositorNodeComposite` | A Group Output node whose first input is a Color socket |
| `action.fcurves`, `action.groups` | Read them from the slot's channelbag |
| Passes named `Z`, `DiffCol`, `IndexMA` | `Depth`, `Diffuse Color`, `Material Index` |

Many compositor node menus also became input sockets in 5.0, so a property such as `glare_type` may need to be set on an input.

## Choosing the engine

```python
scene.render.engine = 'BLENDER_EEVEE' if bpy.app.version >= (5, 0, 0) else 'BLENDER_EEVEE_NEXT'
```

## Curves, in 4.4 and later

```python
from bpy_extras import anim_utils
ad = obj.animation_data
bag = anim_utils.action_get_channelbag_for_slot(ad.action, ad.action_slot)
for fc in bag.fcurves:
    ...
```

## Compositor, 5.0 and later

```python
tree = bpy.data.node_groups.new("Comp", 'CompositorNodeTree')
scene.compositing_node_group = tree
layers = tree.nodes.new('CompositorNodeRLayers')
out = tree.nodes.new('NodeGroupOutput')
tree.interface.new_socket(name="Image", in_out='OUTPUT', socket_type='NodeSocketColor')
tree.links.new(layers.outputs["Image"], out.inputs["Image"])
```
