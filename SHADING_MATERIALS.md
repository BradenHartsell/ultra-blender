# Blender Shading & Materials (node trees)

Materials are **shader node trees** built around **Principled BSDF** (a physically-based uber-shader).

## Create a material in Python
```python
mat = bpy.data.materials.new("Metal"); mat.use_nodes = True
nt = mat.node_tree; nodes, links = nt.nodes, nt.links
bsdf = nodes.get("Principled BSDF")              # auto-created with use_nodes
bsdf.inputs["Base Color"].default_value = (0.8, 0.1, 0.1, 1)
bsdf.inputs["Metallic"].default_value  = 1.0
bsdf.inputs["Roughness"].default_value = 0.2
obj.data.materials.append(mat)                   # assign to the object
```
- **Principled BSDF** maps directly to PBR: Base Color, Metallic, Roughness, Normal, Emission, Alpha, plus Transmission (glass), Coat (clearcoat), Sheen, Subsurface, Anisotropic, IOR. These are the same knobs as three.js `MeshPhysicalMaterial`: **Blender is where you author them**, and the glTF exporter maps Principled → the web material.

## Wiring texture maps (PBR from images)
```python
tex = nodes.new('ShaderNodeTexImage'); tex.image = bpy.data.images.load("/t/color.png")
links.new(tex.outputs["Color"], bsdf.inputs["Base Color"])

rough = nodes.new('ShaderNodeTexImage'); rough.image = bpy.data.images.load("/t/rough.png")
rough.image.colorspace_settings.name = 'Non-Color'        # data maps MUST be Non-Color
links.new(rough.outputs["Color"], bsdf.inputs["Roughness"])

nrm = nodes.new('ShaderNodeNormalMap'); nimg = nodes.new('ShaderNodeTexImage')
nimg.image = bpy.data.images.load("/t/normal.png"); nimg.image.colorspace_settings.name = 'Non-Color'
links.new(nimg.outputs["Color"], nrm.inputs["Color"]); links.new(nrm.outputs["Normal"], bsdf.inputs["Normal"])
```
- **Color-space discipline (identical to three.js):** albedo/emission = **sRGB**; normal/roughness/metallic/AO/displacement = **Non-Color** (linear). Mis-tagging is the classic "looks wrong" bug.

## Procedural textures (no image files)
- `ShaderNodeTexNoise` (fbm), `ShaderNodeTexVoronoi`, `ShaderNodeTexWave`, `ShaderNodeTexGradient`, plus `ShaderNodeMapping` + `ShaderNodeTexCoord` for placement and `ShaderNodeValToRGB` (ColorRamp) / `ShaderNodeMix` (set `data_type = 'RGBA'`) / math nodes to shape them. Resolution-independent; great for surfaces (rust, marble, wood, terrain).

## World / environment (IBL: the #1 realism lever)
```python
w = bpy.data.worlds.new("World"); bpy.context.scene.world = w; w.use_nodes = True   # an empty start has no world
env = w.node_tree.nodes.new('ShaderNodeTexEnvironment'); env.image = bpy.data.images.load("/hdri/studio.hdr")
w.node_tree.links.new(env.outputs['Color'], w.node_tree.nodes['Background'].inputs['Color'])
```
- HDRI world = image-based lighting (same principle as three.js `scene.environment`). BlenderMCP's Poly Haven import sets this up automatically.

## Special materials
- **Glass:** Transmission Weight 1, low Roughness, IOR about 1.45. **Emission:** Emission Color + Emission Strength (glow; pairs with bloom). **Car paint:** Coat Weight. **Skin/wax/marble:** Subsurface Weight. **Fabric:** Sheen Weight. These are the input names in 4.x; the older short names raise a KeyError.

## Tips
- Reuse one material across objects; vary per-object via attributes or geometry-nodes **Set Material**.
- For web export, **stick to Principled BSDF**, since glTF maps it 1:1. Exotic procedural node graphs won't survive glTF, so **bake them to image textures** first (see UV_TEXTURING / IMPORT_EXPORT).
