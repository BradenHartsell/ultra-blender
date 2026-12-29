# Blender Compositing (post-processing render passes)

The compositor is a node graph that post-processes rendered images, the "after render" stage (Blender's analog of the three.js post stack, but offline and higher quality).

## Enable & basics
This is the 4.x form. In 5.0 `scene.node_tree` and the Composite node are gone; see VERSIONS.md.
```python
scene.use_nodes = True
nt = scene.node_tree; nodes, links = nt.nodes, nt.links
rl    = nodes.new('CompositorNodeRLayers')     # render layers / passes input
comp  = nodes.new('CompositorNodeComposite')   # final output
glare = nodes.new('CompositorNodeGlare'); glare.glare_type = 'BLOOM'
links.new(rl.outputs['Image'], glare.inputs['Image'])
links.new(glare.outputs['Image'], comp.inputs['Image'])
```
- Runs automatically after each render while `use_nodes` is on. Add a `CompositorNodeViewer` to preview.

## Render passes / AOVs (the real power)
- Enable passes on the view layer (`view_layer.use_pass_z`, `use_pass_normal`, `use_pass_ambient_occlusion`, `cycles.use_pass_*`, plus custom **AOVs**). Then composite them independently: tweak diffuse/spec/AO separately, depth-based fog/DOF, per-object masks from **Cryptomatte** or object index.

## Common nodes
- **Glare** (bloom/streaks/fog glow), **Lens Distortion** (chromatic aberration), **Color Balance / RGB Curves / Hue-Sat** (grade), **Denoise** (clean EXR passes), **Mix / AlphaOver** (layer composite), **Defocus / Z-Combine** (depth DOF), **Cryptomatte** (object masks), vignette via an ellipse mask + Mix.

## Workflow
Render multilayer EXR with passes → grade + glare/DOF/vignette in the compositor → output final PNG/EXR. A `CompositorNodeOutputFile` node can write multiple passes/versions in one render.

## Tips
- Keep grading in the compositor (non-destructive) instead of baking into materials.
- For stills, compositing is where "rendered" becomes "polished": bloom on emissives, subtle vignette, depth haze, final color grade.
