# Blender Geometry Nodes (procedural geometry)

Blender's modern non-destructive procedural-geometry system: instancing, scatter, parametric models, deformation. It's a `NODES` modifier running a node group.

## What it is
- A **node graph** (`GeometryNodeTree`) that takes input geometry and outputs modified geometry, evaluated live as a modifier. Non-destructive, parametric (exposed inputs become modifier sliders), and **fast/instanced** (millions of points/instances cheaply).
- Flow: **Group Input → [operate on geometry + fields] → Group Output**. Data is geometry plus **fields** (per-element functions like Position, Normal, Index, Random Value, and named attributes) that feed node inputs.

## Build one in Python
```python
ng = bpy.data.node_groups.new("Scatter", 'GeometryNodeTree')
# 4.x: declare the interface (inputs/outputs) on ng.interface, NOT the old inputs/outputs collections:
ng.interface.new_socket("Geometry", in_out='INPUT',  socket_type='NodeSocketGeometry')
ng.interface.new_socket("Geometry", in_out='OUTPUT', socket_type='NodeSocketGeometry')
nodes, links = ng.nodes, ng.links
gin  = nodes.new('NodeGroupInput'); gout = nodes.new('NodeGroupOutput')
dist = nodes.new('GeometryNodeDistributePointsOnFaces')
inst = nodes.new('GeometryNodeInstanceOnPoints')
links.new(gin.outputs['Geometry'], dist.inputs['Mesh'])
links.new(dist.outputs['Points'],  inst.inputs['Points'])
links.new(inst.outputs['Instances'], gout.inputs['Geometry'])
mod = obj.modifiers.new("GN", 'NODES'); mod.node_group = ng
```

## Workhorse nodes
- **Distribute Points on Faces** (scatter, density by field), **Instance on Points** (place objects/collections), **Realize Instances** (bake instances → real geometry, needed before export).
- **Set Position** (displace by a field: terrain, deformation), **Curve to Mesh** (sweep a profile along a curve: cables, growth), **Subdivide/Extrude/Boolean Mesh**, **Mesh to Points / Points to Vertices**, **Set Material**, **Capture Attribute**, **Store/Named Attribute**.
- **Fields for variation:** Position, Normal, Index, **Random Value**, and Noise/Voronoi textures → drive density, scale, rotation, color.

## Recipes
- **Scatter** rocks/grass/trees: Distribute Points on Faces (density × noise/weight) → Instance on Points (rotation from Align-to-normal + Random Value, scale from Random Value).
- **Parametric model:** expose dimensions as `ng.interface` inputs → build from primitive/curve nodes → user tweaks via modifier sliders.
- **Procedural terrain/detail:** Set Position with a Noise field; **cables/pipes:** Curve to Mesh with a circle profile.

## Export note (critical for web)
- Geometry-nodes output is **procedural**. For glTF/static export it must be made concrete: add a **Realize Instances** node and **apply the modifier** (or `Mesh to Volume`/convert) so real geometry exists. Otherwise instances may not export. See IMPORT_EXPORT / BEST_PRACTICES.
