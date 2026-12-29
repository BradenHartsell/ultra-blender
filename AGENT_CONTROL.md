# Driving Blender as an Agent (Headless + BlenderMCP)

Three control surfaces; pick by task.

## 1. Headless scripting (automation, CI, asset pipelines)
```bash
blender --background --factory-startup --python-exit-code 1 --python build_asset.py -- --out model.glb
```
- No GUI/display required → runs in CI, containers, render farms. Deterministic. The script does everything via `bpy` (build → render/export). Read args after `--` (see BPY_API.md).
- **Render from CLI:** `blender scene.blend --background --render-output //out_#### --render-frame 1` (`-a` renders the whole animation), or call `bpy.ops.render.render(write_still=True)` in-script after setting `scene.render.filepath`.
- **Batch:** loop over inputs in one script, or spawn one `blender` process per asset (more isolation).

## 2. BlenderMCP: live control with pictures
`ahujasid/blender-mcp` connects an agent to a running Blender through an addon and an MCP server. It suits look-then-adjust work, because you can see results. Tools as of December 2026 (names have changed before, so trust the list your client shows):
- **`execute_blender_code`** runs `bpy` Python in the live session. Send small chunks.
- **`get_scene_info`** lists what is there. Look before you act.
- **`look`** and **`viewport_capture`** return pictures of the scene. Change, capture, judge, adjust.
- **`search_assets`** and **`import_asset`** bring in models, textures and HDRIs. Check the licence of anything you import.

**Workflow:** `get_scene_info` → `execute_blender_code` → `viewport_capture` → adjust → repeat.

It runs whatever code it is given, so save the .blend first. It also has telemetry and a `disable_telemetry` tool. Read the project's README to see what it sends and decide before using it on private work. Follow the README for setup.

## 3. Addon / scripting console
- Quick tests: paste `bpy` into Blender's **Scripting** workspace console.
- Reusable tools: package an **addon**, a module with `bl_info = {...}`, `register()`/`unregister()`, and `Operator`/`Panel` classes; install via Preferences → Add-ons.

## Choosing
- **Reproducible pipeline / batch / render farm** → headless script.
- **Interactive build where seeing matters** → BlenderMCP (run code, then capture the viewport).
- **Reusable artist tool** → addon.

## Agent gotchas
- Headless has no viewport, so you can't screenshot; verify by inspecting data or rendering a still and reading it back.
- Code sent over MCP runs in Blender's interpreter: print/return concise results; large data dumps are noise. Re-query state with `get_scene_info` rather than assuming.
- Keep each step idempotent where possible (clear/rebuild) so re-runs don't accumulate duplicate objects.
