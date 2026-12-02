# What changes when a Houdini dust flipbook gets twice as wide?

[Read the original Digital Garden study](https://digitalgarden.si/blog/houdini-pyro-dust-flipbook-threejs/)

![A dust flipbook baked in SideFX Labs and sampled at several points in Three.js](https://digitalgarden.si/marketing/research/houdini-workbooks-20261202/houdini-pyro-dust-flipbook-threejs.png)

A chip breaking away and a chip hitting the floor give a dust effect two different starting times. The study follows the event positions from Houdini into Three.js so the sprite appears where the debris lands.

Each frame started as the same 116 × 116 projection. In one 800 × 448 view, increasing the atlas from 2K to 4K changed the mean 8-bit RGB channel value by 0.07189 levels. Halving the sequence from 64 to 32 frames changed it by 0.35153. The article includes a separate close-up and the alpha-edge test used to check how the sprites blend.

[SideFX Pyro Solver documentation](https://www.sidefx.com/docs/houdini/nodes/sop/pyrosolver.html)
