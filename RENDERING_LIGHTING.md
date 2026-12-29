# Blender Rendering & Lighting (Cycles / EEVEE)

Get a beautiful image out.

## Engines: Cycles vs EEVEE
- **Cycles**: physically based path tracer with true GI, caustics, accurate glass/SSS. Slower, GPU-accelerated. Use for stills / hero shots / product viz.
- **EEVEE** (4.x "EEVEE Next"): real-time raster with screen-space GI/reflections/shadows + ray tracing. Fast; great for animation/previews and close to Cycles for many scenes.
```python
scene = bpy.context.scene
scene.render.engine = 'CYCLES'                 # or 'BLENDER_EEVEE_NEXT' (4.2 to 4.5), 'BLENDER_EEVEE' (5.0 on)
scene.cycles.samples = 256                     # quality vs time
scene.cycles.device = 'GPU'                    # configure GPU devices in preferences first
scene.cycles.use_denoising = True              # OptiX/OIDN, fewer samples needed
```

## Output
```python
r = scene.render
r.resolution_x, r.resolution_y, r.resolution_percentage = 1920, 1080, 100
r.film_transparent = True                      # alpha background (composite over UI/web)
r.image_settings.file_format = 'PNG'           # 'OPEN_EXR' for compositing/HDR
r.filepath = "/out/hero_"
bpy.ops.render.render(write_still=True)        # still; animation = set frame range + animation=True
```
- Headless: `blender scene.blend -b -o //out_#### -F PNG -f 1` (still) / `-a` (animation). See AGENT_CONTROL.md.

## Tone mapping & color (the realism lever: same idea as three.js)
- `scene.view_settings.view_transform = 'AgX'` (4.x default; filmic highlight rolloff) or `'Filmic'`; tune `scene.view_settings.exposure` / `.look`. Without a filmic view transform highlights blow out. This is Blender's equivalent of ACESFilmic/AgX in three.js.

## Lighting (IBL first, then key lights)
- **HDRI world = image-based lighting**, the #1 realism lever (world setup in SHADING_MATERIALS.md; Poly Haven via BlenderMCP auto-sets it).
- Lights: `bpy.data.lights.new(name, 'AREA'|'SUN'|'POINT'|'SPOT')`, wrap in an object. **Area** = soft studio (set `size`); **Sun** = parallel (set `angle` for soft shadows); set `energy` (watts) + `color`.
```python
light = bpy.data.lights.new("Key", 'AREA'); light.energy = 1000; light.size = 2
lo = bpy.data.objects.new("Key", light); bpy.context.collection.objects.link(lo); lo.location = (4, -4, 6)
```
- Favor HDRI + one or two area/sun keys over many points. Balance `view_settings.exposure` + world strength rather than cranking energies.

## Camera
```python
cam = bpy.data.cameras.new("Cam"); co = bpy.data.objects.new("Cam", cam)
bpy.context.collection.objects.link(co); scene.camera = co
cam.lens = 50                                  # mm; less distortion than wide angles
cam.dof.use_dof = True; cam.dof.focus_object = hero; cam.dof.aperture_fstop = 2.8   # depth of field
```

## Tips
- Cycles quality = samples + denoise + enough light bounces; EEVEE quality = enable GI/reflections/shadows/ray-tracing.
- Render a quick low-sample pass to check composition first.
- AgX turns very bright, saturated colors pale by design. If a colored surface looks washed out, lower the light on it or darken its base color.
- To find which light is spoiling a shot, render the same frame with one light on at a time and compare.
- For animation, read LONG_RENDERS.md first.
- Output multilayer EXR if you'll composite (COMPOSITING.md).
