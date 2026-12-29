---
name: ultra-blender
description: Drive Blender (the 3D creation app) as an agent via the bpy Python API, headless CLI (blender --background --python), and BlenderMCP (live control + viewport screenshots). Covers modeling/bmesh, modifiers, geometry nodes, shader/material node trees, UV unwrap & texture baking, sculpting/retopo, Cycles/EEVEE rendering & lighting, rigging & animation, physics simulation, compositing, and import/export (incl. glTF for the web). Use whenever a task involves Blender, a .blend file, bpy scripting, 3D modeling/sculpting, procedural geometry, baking normal/AO maps, rigging/animating a 3D model, an offline render, or generating/exporting 3D assets (glTF/GLB/FBX/OBJ/USD), even if the user only says "make a 3D model", "automate Blender", or "bake a normal map". Scope is the Blender app and offline asset creation; for displaying or animating 3D inside a web page/browser, use a three.js skill instead (Blender authors the asset; three.js shows it).
license: MIT
---

# Ultra-Blender

Blender is enormous, but for an **agent** the entry point is narrow and powerful: you don't click the GUI, you **script it in Python (`bpy`)**. This skill is about (a) how to drive Blender programmatically and (b) which subsystem to reach for. Written for Blender 4.5 LTS. Most snippets were run in 4.5.5. Several names changed in 5.0, so read [VERSIONS.md](VERSIONS.md) if `bpy.app.version` says 5 or later.

## How an agent drives Blender (pick one)

1. **Headless Python script**: the workhorse for automation/asset pipelines:
   ```bash
   blender --background --python script.py                          # no GUI; run and exit
   blender base.blend --background --python script.py -- arg1 arg2  # args after `--`
   ```
   The script uses `bpy` to build/modify/render/export. Deterministic, CI-friendly, no display needed.
2. **BlenderMCP** (`ahujasid/blender-mcp`): live control of a *running* Blender from your agent over MCP. Run `bpy` in the session, inspect the scene, and capture the viewport so you can see the result, plus asset search and import. Tool names change between releases, so read the list your client shows. Best for interactive "look-then-adjust" work. → [AGENT_CONTROL.md](AGENT_CONTROL.md)
3. **Scripting console / addon**: paste `bpy` into Blender's Python console, or ship an addon (`bl_info` + operators/panels) for reusable tools.

**Mental model:** `bpy.data` = the document (all datablocks), `bpy.context` = current selection/scene/mode, `bpy.ops` = the GUI operators (context-sensitive; prefer the data API where you can). Details + gotchas → [BPY_API.md](BPY_API.md)

## Domain map: what to reach for

| You want to… | Subsystem | Companion |
|---|---|---|
| Build/edit mesh geometry in code | bmesh + modifiers | [MODELING.md](MODELING.md) |
| Procedural / parametric / scatter geometry | Geometry Nodes | [GEOMETRY_NODES.md](GEOMETRY_NODES.md) |
| Materials, procedural textures, shaders | Shader node trees | [SHADING_MATERIALS.md](SHADING_MATERIALS.md) |
| Unwrap UVs, bake normal/AO/lightmaps | UV + baking | [UV_TEXTURING.md](UV_TEXTURING.md) |
| Sculpt, remesh, retopo | Sculpt / remesh | [SCULPTING_RETOPO.md](SCULPTING_RETOPO.md) |
| Render a beautiful still/animation | Cycles/EEVEE + lighting | [RENDERING_LIGHTING.md](RENDERING_LIGHTING.md) |
| Rig + animate | Armatures + actions | [ANIMATION_RIGGING.md](ANIMATION_RIGGING.md) |
| Cloth / fluid / rigid-body / particles | Simulation | [SIMULATION.md](SIMULATION.md) |
| Post-process render passes | Compositor | [COMPOSITING.md](COMPOSITING.md) |
| Import/export, esp. glTF for web | I/O pipeline | [IMPORT_EXPORT.md](IMPORT_EXPORT.md) |
| Units, scale, performance | | [BEST_PRACTICES.md](BEST_PRACTICES.md) |
| What changed in Blender 5 | | [VERSIONS.md](VERSIONS.md) |
| A long animation or a short film | | [LONG_RENDERS.md](LONG_RENDERS.md) |

## Decision guidance
- **Authoring a specific model** (creature, prop, building) → model + sculpt + UV + shade, then export. Organic → sculpt then retopo; hard-surface/parametric → modifiers + bmesh or geometry nodes.
- **Many / varied instances** → Geometry Nodes (non-destructive, instanced) beats hand-modeling.
- **Asset for a web/three.js scene** → model → bake → **glTF with Draco + KTX2**, then load it in three.js. Keep tris/textures within web budgets.
- **Just a render** → camera + HDRI world + Cycles, render headless (RENDERING_LIGHTING).
- **Iterating visually** → BlenderMCP; screenshot the viewport between steps.

## Always
- Automating? Start from a **clean, reproducible scene**: `bpy.ops.wm.read_factory_settings(use_empty=True)`.
- Mind **units & scale** (1 unit = 1 m; apply transforms before export/sim) and **+Z up** (Blender) vs **+Y up** (three.js); the glTF exporter converts axes for you.
- Prefer the **data API** over `bpy.ops` where possible (ops depend on context and are fragile/slow in headless runs; wrap needed ops in `bpy.context.temp_override(...)`).
- In headless runs, pass `--python-exit-code 1`. Without it Blender exits 0 even when your script crashed.
