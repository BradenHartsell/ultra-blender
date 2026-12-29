# Blender Simulation (physics)

Rigid body, cloth, soft body, fluid, particles, hair, force fields. Sims compute over a frame range and are usually **baked** before render/export.

## Rigid body (collisions, stacking, destruction)
```python
bpy.ops.rigidbody.world_add()                  # create the rigid-body world once
with bpy.context.temp_override(object=obj, selected_objects=[obj]):
    bpy.ops.rigidbody.object_add()
obj.rigid_body.type = 'ACTIVE'                 # 'PASSIVE' for static ground/walls
obj.rigid_body.mass = 2; obj.rigid_body.friction = 0.5; obj.rigid_body.restitution = 0.3
obj.rigid_body.collision_shape = 'CONVEX_HULL' # box/sphere/capsule/convex_hull/mesh
```
- Tune `scene.rigidbody_world` substeps/solver iterations for stability (fast/small objects need more).

## Cloth & soft body
- Modifier-based: `obj.modifiers.new("Cloth", 'CLOTH')` / `'SOFT_BODY'`. Set `.settings` (mass, stiffness, damping); add a **Collision** modifier to colliders; **pin** with a vertex group. Cache/bake over the timeline.

## Fluid (Mantaflow): liquid, smoke, fire
- A **Domain** object (`FLUID` modifier, `fluid_type='DOMAIN'`) bounds the sim; **Flow** objects emit; **Effector** objects collide. Set domain resolution (quality vs time), then bake (`bpy.ops.fluid.bake_all()`).

## Particles & hair
- `obj.modifiers.new("P", 'PARTICLE_SYSTEM')` → `obj.particle_systems[0].settings`: `type='EMITTER'` (rain/sparks/debris) or `'HAIR'` (fur/grass, with children for density). Modern hair = curves + geometry nodes.

## Force fields
- `bpy.ops.object.effector_add(type='WIND'|'FORCE'|'TURBULENCE'|'VORTEX')` to push particles/cloth/soft body/fluid.

## Bake & export
- Sims are frame-dependent → **bake caches** (rigidbody point cache, fluid bake, cloth cache) for deterministic playback/render.
- For glTF/web: raw sims don't export, so **bake the motion to keyframes** (`bpy.ops.nla.bake`, visual keying) so baked transforms travel. (Or do interactive physics on the three.js side with Rapier.)

## Tips
- Headless sims: step the frame range and bake. Raise resolution/substeps only as needed; cost scales steeply.
- Cinematic destruction/cloth → bake in Blender; interactive gameplay physics → Rapier in three.js.
