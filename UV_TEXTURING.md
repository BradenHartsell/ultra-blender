# Blender UV Unwrapping & Texture Baking

Map textures onto meshes, and bake detail/lighting into images.

## UV unwrapping
A UV map flattens the 3D surface to 2D so textures (and baked maps) apply correctly. Mark **seams** where the surface should cut open, then unwrap.
```python
bpy.ops.object.mode_set(mode='EDIT')
bpy.ops.mesh.select_all(action='SELECT')
bpy.ops.uv.unwrap(method='ANGLE_BASED', margin=0.001)        # after marking seams
# or fully automatic (no seams needed):
bpy.ops.uv.smart_project(angle_limit=1.15, island_margin=0.02)
bpy.ops.object.mode_set(mode='OBJECT')
```
- `smart_project` = fast automatic unwrap (great for props/baking). `unwrap` (Angle-Based/Conformal) = controlled unwrap from seams (characters, hero assets). UV maps live in `mesh.uv_layers` (you can have several). `bpy.ops.uv.pin()` holds positions across re-unwraps. Geometry Nodes has a UV Unwrap node for procedural cases.

## Texture baking: `bpy.ops.object.bake`
Baking renders surface data into an image: high→low-poly normals, AO, lightmaps, or flattening a procedural material to textures so it survives glTF export.
```python
img = bpy.data.images.new("bake_normal", 2048, 2048)
node = mat.node_tree.nodes.new('ShaderNodeTexImage'); node.image = img
mat.node_tree.nodes.active = node                            # bake writes to the ACTIVE image node
scene.render.engine = 'CYCLES'
bpy.ops.object.bake(type='NORMAL', margin=8)                 # 'NORMAL'|'AO'|'DIFFUSE'|'ROUGHNESS'|'COMBINED'|'EMIT'
img.filepath_raw = "/out/normal.png"; img.file_format = 'PNG'; img.save()
```
- **High→low poly:** select high-poly + active low-poly, `bpy.ops.object.bake(type='NORMAL', use_selected_to_active=True, cage_extrusion=0.05)` → bakes fine detail into the low-poly's normal map (the standard game/web workflow).
- **Procedural → texture:** bake `DIFFUSE`/`COMBINED` so a node-heavy material becomes a plain image map glTF can carry.
- Bake-target colorspace: normal/roughness/AO = **Non-Color**; diffuse/emit = sRGB.

## Texture painting
- `bpy.ops.paint.add_texture_paint_slot(...)` creates paintable image layers; texture-paint mode for hand-painting. For agents, baking + procedural materials are usually more reliable than paint.

## Web workflow (ties to IMPORT_EXPORT + three.js)
Unwrap → bake high-poly detail into a low-poly **normal map** → assemble the PBR set (color/roughness/metal/AO) → assign to Principled → export glTF with the baked maps (KTX2-compress after). Keep texture resolution web-appropriate.
