# What survives a terrain bake from Houdini to Three.js?

[Full desktop experiment and reproduction kit](https://digitalgarden.si/blog/procedural-terrain-in-threejs/) · [中文原文](https://digitalgarden.si/zh/blog/procedural-terrain-in-threejs/)

![The baked procedural terrain and Houdini heightfield under the same Three.js camera](https://digitalgarden.si/marketing/research/procedural-terrain-20261125/terrain-comparison.png)

On an RTX 5070 Ti, the Procedural Terrains 2.1.0 live generation path worked with WebGL2. The exported GLBs loaded in both Three.js r187 renderers. The original Houdini GLB opened in the viewer even though the validator found two out-of-range indices. Rebuilding the affected triangles from the native Houdini geometry removed the validator errors and warnings.

The default bake flattened 4,477 negative heights to zero. Adding eight units before baking and subtracting eight on readback kept every one of them, with a mean absolute error of 0.00396 world units.

The full experiment includes 16 desktop runs, 480 GPU time samples, and a runnable lab with the Houdini fixture and scripts. Codex assisted with the tests and writing.

[Download the reproducible lab](https://digitalgarden.si/marketing/research/procedural-terrain-20261125/terrain-webgpu-repro.zip) · [GPU timing data](https://digitalgarden.si/marketing/research/procedural-terrain-20261125/gpu-samples.csv)
