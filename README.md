# ultra-blender

A skill that helps AI agents drive Blender from Python: modeling, materials, lighting, rendering, rigging, simulation, baking and export.

It's a set of short guides. `SKILL.md` helps the agent pick the right one, so it doesn't have to read all of them.

It's written for **Blender 4.5 LTS**. The main snippets were run in 4.5.5. `VERSIONS.md` lists what changed in Blender 5, taken from the official release notes. The Blender 5 code hasn't been run.

## Install

Clone it into the folder your agent reads skills from. For Claude Code:

```bash
git clone https://github.com/BradenHartsell/ultra-blender ~/.claude/skills/ultra-blender
```

You need Blender installed. The agent can run it without a window, or control an open one through [blender-mcp](https://github.com/ahujasid/blender-mcp), a separate project.

## What's inside

| File | What it helps with |
|---|---|
| `AGENT_CONTROL.md` | Running Blender from the command line or live |
| `BPY_API.md` | The Python API and its common traps |
| `MODELING.md`, `GEOMETRY_NODES.md`, `SCULPTING_RETOPO.md` | Making shapes |
| `SHADING_MATERIALS.md`, `UV_TEXTURING.md` | Surfaces and baking |
| `RENDERING_LIGHTING.md`, `COMPOSITING.md` | Lights, cameras and finished pictures |
| `ANIMATION_RIGGING.md`, `SIMULATION.md` | Movement |
| `LONG_RENDERS.md` | Getting through a long animation on one computer |
| `IMPORT_EXPORT.md` | glTF for the web, and other formats |
| `VERSIONS.md` | Changes in Blender 5 |

Making a film with it? [short-film-craft](https://github.com/BradenHartsell/short-film-craft) covers story, pacing, sound and checks.

MIT licensed. Not affiliated with the Blender Foundation. Blender is a trademark of the Blender Foundation.
