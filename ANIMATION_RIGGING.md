# Blender Animation & Rigging

Keyframes, drivers, armatures, constraints, shape keys.

## Keyframe animation (any property)
```python
obj.location = (0, 0, 0); obj.keyframe_insert("location", frame=1)
obj.location = (0, 0, 5); obj.keyframe_insert("location", frame=24)
# also rotation_euler, scale, most RNA props, and custom props via data path '["myprop"]'
```
- In 4.x, curves live in `obj.animation_data.action.fcurves` (5.0 removed it; VERSIONS.md has the form that works in both); set per-key interpolation/easing (`fcurve.keyframe_points[i].interpolation = 'BEZIER'|'LINEAR'|'CONSTANT'`). Range/fps: `scene.frame_start/end`, `scene.render.fps`.

## Drivers (procedural relationships)
```python
fc = obj.driver_add("location", 2)             # drive Z
d = fc.driver; d.type = 'SCRIPTED'; d.expression = "var * 2"
v = d.variables.new(); v.targets[0].id = other; v.targets[0].data_path = "location.x"
```
- Wire one property to another via an expression: gears, rig controls, parametric setups.

## Armatures & rigging
```python
arm = bpy.data.armatures.new("Rig"); rig = bpy.data.objects.new("Rig", arm)
bpy.context.collection.objects.link(rig); bpy.context.view_layer.objects.active = rig
bpy.ops.object.mode_set(mode='EDIT')           # edit_bones exist only in EDIT mode
b  = arm.edit_bones.new("upper"); b.head = (0,0,0); b.tail = (0,0,1)
b2 = arm.edit_bones.new("lower"); b2.head = (0,0,1); b2.tail = (0,0,2); b2.parent = b; b2.use_connect = True
bpy.ops.object.mode_set(mode='POSE')           # pose_bones exist in POSE mode
```
- **Skinning:** `bpy.ops.object.parent_set(type='ARMATURE_AUTO')` (auto weights) or assign `mesh.vertex_groups` per bone; deform via the Armature modifier.
- **Animate:** transform `rig.pose.bones["upper"]` in POSE mode and keyframe.

## Constraints (rig logic / targeting)
```python
obj.constraints.new('TRACK_TO').target = camera                  # always face target
ik = pose_bone.constraints.new('IK'); ik.target = ctrl; ik.chain_count = 2   # inverse kinematics
```
- Common: `COPY_LOCATION/ROTATION`, `TRACK_TO`, `IK`, `CHILD_OF`, `LIMIT_*`, `ARMATURE`. IK + control bones = a usable rig.

## Actions & NLA
- An **Action** is a reusable clip (a bundle of fcurves). Store several (walk/run/idle) and layer/blend them non-destructively in the **NLA** (`obj.animation_data.nla_tracks`). glTF exports actions as named animations (→ three.js `useAnimations`).

## Shape keys (morph targets)
```python
obj.shape_key_add(name="Basis"); k = obj.shape_key_add(name="Smile")
# k.data[i].co = ... per-vertex target; k.value 0..1 blends it
```
- Export as glTF morph targets, then drive expressions/blendshapes in three.js.

## Tips
- **Bake** constraint/sim-driven motion to keyframes before export (`bpy.ops.nla.bake`, visual keying) so glTF carries it.
- For web/game rigs keep bone counts modest and apply rest transforms.
