# Blender Modeling (bmesh, modifiers, curves)

Programmatic mesh creation/editing.

## Primitives (quick start)
```python
bpy.ops.mesh.primitive_cube_add(size=2, location=(0,0,0))
# also: primitive_uv_sphere_add, _cylinder_add, _cone_add, _torus_add, _plane_add, _ico_sphere_add, _grid_add, _monkey_add
obj = bpy.context.active_object
```
Or fully data-API: build a `mesh` and `mesh.from_pydata(verts, edges, faces)` (see BPY_API.md).

## bmesh: the real mesh-editing API
`bmesh` gives topological access (verts/edges/faces), far more robust than nudging `bpy.ops.mesh.*`.
```python
import bmesh
# Object mode (offline edit):
bm = bmesh.new(); bm.from_mesh(obj.data)
bm.verts.ensure_lookup_table()                 # before indexing bm.verts[i]
# … operate …
bm.to_mesh(obj.data); bm.free(); obj.data.update()

# Edit mode (live):
bm = bmesh.from_edit_mesh(obj.data)
# … operate on bm.verts / bm.edges / bm.faces …
bmesh.update_edit_mesh(obj.data)
```
- **Ops** (transformation-free; move returned geom yourself): `bmesh.ops.create_cube/create_uvsphere/...`, `extrude_face_region`, `extrude_edge_only`, `inset_individual`, `bevel`, `subdivide_edges`, `bridge_loops`, `dissolve_faces/edges/verts`, `recalc_face_normals`, `remove_doubles`.

## Modifiers: the non-destructive stack (prefer over manual edits)
```python
m = obj.modifiers.new(name="Subsurf", type='SUBSURF'); m.levels = 2
obj.modifiers.new("Bevel", 'BEVEL').width = 0.02
mir = obj.modifiers.new("Mirror", 'MIRROR'); mir.use_axis = (True, False, False)
boo = obj.modifiers.new("Bool", 'BOOLEAN'); boo.operation = 'DIFFERENCE'; boo.object = cutter; boo.solver = 'EXACT'
bpy.ops.object.modifier_apply(modifier=m.name)  # bake into geometry when needed (e.g. before export)
```
- Key types: `SUBSURF`, `BEVEL`, `MIRROR`, `ARRAY`, `SOLIDIFY`, `BOOLEAN`, `SHRINKWRAP`, `LATTICE`, `DECIMATE` (reduce tris for web), `REMESH`, `NODES` (geometry nodes), `WELD`, `WIREFRAME`, `DISPLACE`. Leave the stack live for flexibility; apply before export/sim.

## Booleans (hard-surface cut/combine)
- `BOOLEAN` modifier (`DIFFERENCE`/`UNION`/`INTERSECT`) with a cutter object; `solver='EXACT'` for clean results. Hide the cutter from render (`cutter.hide_render = True`). 

## Curves, text, metaballs
- Curves: `bpy.data.curves.new(name, 'CURVE')` + Bézier/NURBS splines → set `bevel_depth`/`extrude` for pipes/ropes/paths; `bpy.ops.object.convert(target='MESH')` to bake.
- 3D text: `bpy.data.curves.new(name, 'FONT')` → set `body`, `extrude`, `bevel_depth`.

## Normals & cleanup
- `bpy.ops.object.shade_smooth()` / `shade_flat()`; "smooth by angle" modifier (4.x) for auto-smoothing. Fix dark faces with `bmesh.ops.recalc_face_normals`. Remove doubles (merge by distance) to weld seams.

## Tips
- Build with modifiers + bmesh **non-destructively**; **apply transforms** before export/boolean/sim.
- Keep topology clean (quads, even density) if the model will be subdivided, deformed, or sculpted. For web, watch the triangle budget: `DECIMATE` or retopo heavy meshes.
