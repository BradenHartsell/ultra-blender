# Blender Sculpting & Retopology

High-detail organic shaping, then clean topology for animation/export. Sculpting is brush-driven (interactive), so this leans conceptual + the **scriptable** remesh/decimate ops an agent actually controls.

## Sculpt mode
- `bpy.ops.object.mode_set(mode='SCULPT')`. Brushes (Draw, Clay Strips, Grab, Crease, Smooth, Inflate, Pinch) shape the surface like clay. For agents: you mostly *set up* sculpting, or drive remesh/detail ops; freehand strokes are a human/interactive task (or via BlenderMCP with viewport feedback).
- **Dyntopo** (dynamic topology) adds/removes geometry while sculpting (detail on demand). **Multiresolution** modifier sculpts at subdivided levels non-destructively (sculpt high, keep a low base).

## Remeshing (scriptable: make sculpts usable)
```python
obj.data.remesh_voxel_size = 0.02
bpy.ops.object.voxel_remesh()                  # uniform watertight topology from a messy sculpt
# or the Remesh modifier:
m = obj.modifiers.new("Remesh", 'REMESH'); m.mode = 'VOXEL'; m.voxel_size = 0.02
# auto quad retopo:
bpy.ops.object.quadriflow_remesh(target_faces=5000)
```
- **QuadriFlow** gives cleaner quad topology automatically, which makes it good auto-retopo for static web assets.

## Retopology
Clean, animation-ready topology over a high-detail sculpt. Manual retopo is interactive; **auto-retopo** (QuadriFlow/Remesh) is scriptable and usually "good enough" for static/web. After retopo: UV unwrap the low-poly, then **bake the sculpt's detail into a normal map** (UV_TEXTURING.md).

## Decimate (fast triangle reduction)
```python
m = obj.modifiers.new("Decimate", 'DECIMATE'); m.ratio = 0.25   # keep 25% of tris
bpy.ops.object.modifier_apply(modifier=m.name)
```
- Quick polycount cut for web budgets (less clean than retopo, but instant).

## The sculpt → web pipeline
High-detail sculpt (dyntopo/multires) → remesh/retopo to clean low-poly → UV unwrap → **bake normal/AO** high→low → texture → export glTF. That's how you get film-detail looks at web triangle counts.
