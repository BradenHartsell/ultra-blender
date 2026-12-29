# Blender Import / Export (glTF for web + other formats)

Get assets in and out, especially **glTF tuned for three.js/web**.

## glTF/GLB export (the web format): `bpy.ops.export_scene.gltf`
```python
bpy.ops.export_scene.gltf(
    filepath="/out/model.glb",
    export_format='GLB',                          # single binary, preferred for web
    use_selection=True,                            # only selected (or False = whole scene)
    export_apply=True,                             # APPLY MODIFIERS (incl. geometry nodes; realize first)
    export_yup=True,                               # Blender +Z up → glTF/three.js +Y up; keep True
    export_draco_mesh_compression_enable=True,     # Draco geometry compression
    export_draco_mesh_compression_level=6,
    export_image_format='AUTO',                    # PNG/JPEG; KTX2 usually applied after via gltf-transform
    export_animations=True, export_skins=True, export_morph=True,
)
```
- **Materials:** only **Principled BSDF** maps cleanly to glTF, so bake exotic node graphs to textures first (UV_TEXTURING.md).
- **Geometry Nodes / modifiers:** `export_apply=True` bakes them; for instanced geometry, add **Realize Instances** first (GEOMETRY_NODES.md) or instances may be dropped.
- **Orientation:** keep `export_yup=True`, and **apply transforms** before export to avoid scale/rotation surprises in three.js.

## Web optimization handoff
After Blender export, run **`gltf-transform`** (or `gltfpack`) for production:
```bash
gltf-transform optimize model.glb model.opt.glb --texture-compress ktx2
```
- Dedupe, Draco/Meshopt geometry, **KTX2 (Basis) textures**, resize, prune. Then load via `GLTFLoader` + Draco/KTX2 (vanilla) or `useGLTF` (R3F). Watch triangle/texture budgets: `DECIMATE` or retopo heavy meshes (MODELING / SCULPTING_RETOPO).

## Other formats
- **FBX** (`bpy.ops.export_scene.fbx`): Unity/Unreal, animation interchange. **OBJ** (`bpy.ops.wm.obj_export`): simple static meshes. **USD/USDZ** (`bpy.ops.wm.usd_export`): pipelines / iOS AR Quick Look. **Alembic** (`bpy.ops.wm.alembic_export`): baked animation/sim cache. **STL/PLY**: 3D printing / point clouds.
- Imports mirror: `bpy.ops.import_scene.gltf`, `import_scene.fbx`, `wm.obj_import`, `wm.usd_import`, etc.

## Tips
- Export a **copy** of applied geometry; keep the non-destructive source `.blend`.
- Validate the result (gltf-transform `inspect`, or load in three.js): check materials, scale, and that animations/skins survived.
- Headless export pipelines: open `.blend` → select/prepare → `export_scene.gltf` → `gltf-transform optimize`, all in one `blender --background --python` run.
