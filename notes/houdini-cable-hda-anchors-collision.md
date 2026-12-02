# How a cable crosses a step with every vertex above the surface

[Read the original Digital Garden study](https://digitalgarden.si/blog/houdini-cable-hda-anchors-collision/)

![Houdini cable bundles following a sloped surface and stepping over stair treads](https://digitalgarden.si/marketing/research/houdini-workbooks-20261202/houdini-cable-hda-anchors-collision.png)

All 14,220 vertices of a cable mesh cleared the test geometry. Probing its face centers and edge midpoints revealed 234 penetrations, some reaching 0.180 scene units into a step. The segment between two valid samples could still cut across the corner.

Expanding the horizontal collision probes to cover the neighboring centerline span brought the penetration count to zero across 65,285 face and edge samples on the same ramp and stairs. The full study also follows the HDA into Unreal Engine, where editing the guide spline rebuilt the output from 3,498 to 5,016 vertices.

[SideFX Titan EVO cable tool lesson](https://www.sidefx.com/tutorials/titan-evo-cable-tool/)
