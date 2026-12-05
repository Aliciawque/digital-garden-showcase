# What I checked after painting across a UV seam in Houdini

I painted one stroke across a two-quad fixture in Houdini FX 22.0.429 on Windows. The two polygons shared an edge in 3D and occupied separate islands in a single UV tile. That let me check the two sides with the actual texture data.

The input canvas grew from 512 to 1024, and the composite followed it. The existing color, alpha and mask buffers stayed at 512 until I resized the paint layers. I now check the extracted channel sizes before I hand over a texture.

Inside the UV range, all 76 active rows exceeded 0.5 on both sides of the seam. The mean difference was 0.00057. The raw atlas also had 15 active rows outside the mapped range, so I left those out of the seam result.

Hiding the roughness paint layer changed 53,309 pixels in the composite. Cable Unpack still returned the same mask, and the Remap COP still mapped it to roughness 0.65–0.12. After I reopened the 1024 project, all five extracted channels and the roughness map matched their saved values.

The [original Digital Garden article](https://digitalgarden.si/blog/houdini-copernicus-paint-3d/) has the resolution table, seam plot, figures and downloadable Houdini files.

Originally published by Alicia on December 5, 2026. Codex assisted with setup, measurement and drafting. The strokes and sampled data came from the local Houdini test.
