# A WebGPU LOD test with 256 procedural oak trees

[Original Digital Garden study](https://digitalgarden.si/blog/threejs-procedural-tree/)

I used the same camera and placements for 256 low-poly oak trees to see how much work the forest LOD actually saved in Chrome.

On an RTX 5070 Ti, the median WebGPU render time went from **0.399 ms at full detail to 0.305 ms with LOD**. The separate selection pass took a median **0.0067 ms**. Each case had 72 GPU timestamp samples across three fresh Chrome profiles. These times describe measured GPU passes in a desktop fixture.

![The same 256 oak placements and camera. Full detail is on the left and GPU-selected LOD is on the right.](https://digitalgarden.si/marketing/research/threejs-procedural-tree-20261202/oak-forest-full-vs-lod.png)

The WebGL2 fallback printed a warning and drew the complete forest. Both WebGL2 controls reported five draws and 1,448,449 triangles for the scene. The first WebGPU frame also used full detail before the level selection took over.

The official Three.js TreeGenerator gave me a seeded branch skeleton. The separate ForestGenerator handled distant crowns. For a tree I could ship as a regular model, I also baked a seed-1 oak to a **701,676-byte GLB** and reopened it in `GLTFLoader` as wood, leaves and fruit.

The full write-up has the pinned versions, GPU counts, screenshots and downloadable fixture. Codex assisted with the harness, evidence checks and writing. [Read the original study on Digital Garden](https://digitalgarden.si/blog/threejs-procedural-tree/).
