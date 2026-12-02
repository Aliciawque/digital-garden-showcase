# Reading two animations from one Houdini data texture

[Read the original Digital Garden study](https://digitalgarden.si/blog/houdini-ad-board-data-texture/)

![Houdini straight-line and circular tracks sampled in Three.js, with their decoded positions and scales](https://digitalgarden.si/marketing/research/houdini-workbooks-20261202/houdini-ad-board-data-texture.png)

At frame 64, the straight-moving square covered 36 × 36 pixels. On frame 43 it disappeared entirely. Both states came from a 128 × 2 EXR: the column selected the time sample, the row selected the track, and zero scale hid the square.

The same EXR exposed a useful import difference. Unreal Engine 5.8.4 read the circle from file row zero. In Three.js r187, EXRLoader and `texelFetch` returned the straight track at shader row zero. Checking one landmark on each path made the row order visible before interpolation could obscure it.

[SideFX Titan EVO ad board lesson](https://www.sidefx.com/tutorials/titan-evo-ad-boards-shader/)
