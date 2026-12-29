# Blender Best Practices (for agents)

Cross-cutting correctness: units, scale, performance, version, and agent-specific gotchas.

## Units & scale (the silent killer)
- 1 Blender unit = 1 metre. Model at real-world scale (a 2 m door = 2 units). Mismatched scale wrecks physics, bevels, and import into three.js (objects tiny/huge).
- **Apply transforms** before export/boolean/sim: `bpy.ops.object.transform_apply(location=True, rotation=True, scale=True)`. Non-uniform scale especially breaks normals/physics.
- **Axis:** Blender is **+Z up**, glTF/three.js is **+Y up**. The glTF exporter converts (`export_yup=True`). Don't hand-rotate to "fix" it.

## Non-destructive first
- Prefer the **modifier stack** and **geometry nodes** over destructive edits, so you can retune later. Apply only when required (export, boolean dependency, sim). Keep the source `.blend`; export copies.

## Performance
- Instancing (linked duplicates, geometry-nodes instances) over copying. **Decimate/retopo** heavy meshes. Watch viewport vs render cost.
- Render: Cycles → GPU + denoise + adaptive sampling + sane samples; EEVEE for speed. Bake sims/lighting where possible.

## Reproducibility (critical for agents)
- Start clean: `bpy.ops.wm.read_factory_settings(use_empty=True)` and `--factory-startup` so runs don't depend on user prefs/addons.
- Make scripts **idempotent**: clear and rebuild rather than appending, so re-runs don't duplicate objects.
- Prefer the **data API** (`bpy.data`) over `bpy.ops`; wrap unavoidable ops in `bpy.context.temp_override(...)` for headless. (BPY_API.md)

## Versioning
- The API evolves between releases. 4.x notables: **EEVEE Next**, **AgX** default view transform, geometry-node **interface** API (`ng.interface.new_socket`), Principled BSDF renames (**Coat** not "Clearcoat", **Emission Color/Strength**). Check `bpy.app.version`; when unsure, read the API docs for your exact version instead of relying on memory. Blender 5 changes are in VERSIONS.md.

## Web / three.js handoff
- Principled BSDF only (bake exotic shaders); apply modifiers / realize instances; bake high→low normals; glTF + Draco + KTX2 via `gltf-transform`; respect tri/texture budgets. Then load it in three.js. (IMPORT_EXPORT.md)

## Agent gotchas
- New objects must be **linked to a collection** to exist; names auto-`.001` on collision.
- Headless = no viewport, so verify by inspecting data or rendering a still. With BlenderMCP, capture the viewport between steps.
- Sims / constraints / geometry-nodes are procedural: **bake** before export.
- Don't build blind: re-query state (`get_scene_info` / inspect `bpy.data`) instead of assuming the last op succeeded.
