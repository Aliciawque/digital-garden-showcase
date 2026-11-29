# Why adjacent Three.js terrain tiles can crack when their LODs differ

[Read the original experiment, method and full tables](https://digitalgarden.si/blog/houdini-terrain-tile-lod-threejs/) · [中文原文](https://digitalgarden.si/zh/blog/houdini-terrain-tile-lod-threejs/)

![Repeated browser view of the raw magenta seam before stitching and the closed boundary afterward](https://digitalgarden.si/marketing/research/terrain-tile-lod-20261128/seam-webgl.png)

Two tiles read the same Houdini heightfield, yet a 2-unit edge and an 8-unit edge interpolated different heights. The gap reached 0.06059 world units along the seam. On the fine tile I reindexed the shared edge to match the coarse tile’s 32 boundary segments. The sampled gap fell to zero.

I ran 36 desktop trials in Three.js r187 across WebGL2 and WebGPU. The 6,480 browser frame intervals included 216 marked positions. The median at the marked positions was 16.7 ms in all six conditions. This measures warmed browser frame cadence for two tiles, with cold creation, upload and GPU execution outside the timing.

[Reproduction kit](https://digitalgarden.si/marketing/research/terrain-tile-lod-20261128/terrain-tile-lod-repro.zip) · [Frame data](https://digitalgarden.si/marketing/research/terrain-tile-lod-20261128/frame-samples.csv) · [Boundary data](https://digitalgarden.si/marketing/research/terrain-tile-lod-20261128/edge-samples.csv)

By Alicia Lu, 3D technical artist, TA and independent developer. Codex assisted with the harness, data checks and writing.
