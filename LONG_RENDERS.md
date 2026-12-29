# Long renders and scripted films

Lessons from rendering several minutes of animation on one laptop with Blender 4.5.

## Stage by time

- Write one `apply(t)` that sets every object, light and camera for time `t` in seconds, with nothing carried over from the last frame. Then any frame can be rendered or redone alone, in any order, at any frame rate.
- Render each frame yourself: call `apply(t)`, set `scene.render.filepath`, then `bpy.ops.render.render(write_still=True)`. During `render(animation=True)`, an object's `matrix_world` may not be updated yet inside a frame handler, so don't build positions from it there.
- After moving a parent, call `bpy.context.view_layer.update()` before reading a child's world position.
- Random choices come from a fixed seed. Python's `hash()` of a string changes from run to run; use `zlib.crc32`.

## Cost per frame

- Turn on `scene.render.use_persistent_data` so geometry and textures stay loaded between frames.
- In Cycles, read the log. If "Building BVH" repeats for heavy still objects on every frame, that is where the time goes. In our 4.5 scenes, meshes with a single user were rebuilt each frame when anything moved. Linking a second, speck-sized copy of each heavy mesh far out of view made Cycles treat them as instances and saved about seven seconds a frame. Compare pictures before and after if you try it.
- The first frame after loading is slow. Leave it out of your estimate.
- Adaptive sampling with a denoiser beats a high fixed sample count. Too few samples leaves the denoiser smearing wood, brick and grass.

## Surviving

- Skip frames that already exist and are not empty, so a restart continues where it stopped.
- Two Blender processes must not write the same frame range.
- Check for a pause file between frames if other people or jobs need the machine.
- 16-bit 1080p PNGs were about 12 MB each for us. Pack finished shots into a high-quality video, check the frame count, then delete the frames.
- Compare a few new frames with old ones after a partial re-render. We have seen EEVEE runs of the same scene differ by under one percent in brightness. Render whole shots so a difference lands on a cut.

## Traps

- A curve whose points coincide can draw a long stray line. Hide it until it has length.
- Text and other small objects fill badly at a few hundredths of a unit. Build them larger and scale them down.
- A shadow-casting rim light behind a table can throw hard streaks under objects lying on it.
- Close-ups with words need a deep focus. Raise the f-stop well past what looks natural.
