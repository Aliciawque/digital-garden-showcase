# Digital Garden by Alicia

A free interactive 3D flower garden in your browser. Explore four seasons, change the light and colours, listen to nature sounds, and make a flower photograph or a short clip.

**[Visit the garden](https://digitalgarden.si/?utm_source=github&utm_medium=referral&utm_campaign=showcase)** · [中文介绍](README.zh-CN.md) · [What you can do](https://digitalgarden.si/virtual-garden/?utm_source=github&utm_medium=referral&utm_campaign=showcase)

![Spring lily-of-the-valley flowers in Digital Garden by Alicia](https://digitalgarden.si/marketing/spring.jpg)

## Explore and photograph

- Choose spring, summer, autumn or winter, by day or night.
- Move closer to a flower, adjust the wind and recolour plants and light.
- Choose a frame and focus for a still photo, or record a clip up to 10 seconds.
- Save your capture or use native file sharing on a supported browser.
- No account or installation is required. Preferences and captures stay on your device until you choose to share them.

This is an explorable botanical artwork. It is distinct from the personal knowledge-base meaning of “digital garden.”

## Pick a season

| Scene | Plants to look for | Open |
| --- | --- | --- |
| Spring meadow | Lily of the valley, grape hyacinth and fern | [Day](https://digitalgarden.si/play/?season=spring&night=0&lang=en&utm_source=github&utm_medium=referral&utm_campaign=showcase) · [Night](https://digitalgarden.si/play/?season=spring&night=1&lang=en&utm_source=github&utm_medium=referral&utm_campaign=showcase) |
| Summer garden | Lavender, iris and dandelion | [Day](https://digitalgarden.si/play/?season=summer&night=0&lang=en&utm_source=github&utm_medium=referral&utm_campaign=showcase) · [Night](https://digitalgarden.si/play/?season=summer&night=1&lang=en&utm_source=github&utm_medium=referral&utm_campaign=showcase) |
| Autumn field | Wheat, sunflower and cosmos | [Day](https://digitalgarden.si/play/?season=autumn&night=0&lang=en&utm_source=github&utm_medium=referral&utm_campaign=showcase) · [Night](https://digitalgarden.si/play/?season=autumn&night=1&lang=en&utm_source=github&utm_medium=referral&utm_campaign=showcase) |
| Winter snowfield | Snowdrop, hellebore and camellia | [Day](https://digitalgarden.si/play/?season=winter&night=0&lang=en&utm_source=github&utm_medium=referral&utm_campaign=showcase) · [Night](https://digitalgarden.si/play/?season=winter&night=1&lang=en&utm_source=github&utm_medium=referral&utm_campaign=showcase) |

## Made with Houdini and Three.js

Alicia authored the plants in Houdini. GLB assets become an instanced flower scene in Three.js, with live wind, lighting and camera controls. WebGPU rendering has a WebGL2 compatibility mode.

On a phone, a smaller circular patch keeps nearby flowers available for a full horizontal orbit. Pinch to zoom from 1× to 5×; movement across the ground is limited. Device and browser performance varies. Sound starts after a user gesture.

[Read the making-of notes](https://digitalgarden.si/about/?utm_source=github&utm_medium=referral&utm_campaign=showcase#making-of) · [Controls, audio and capture guide](https://digitalgarden.si/guide/?utm_source=github&utm_medium=referral&utm_campaign=showcase)

## Mechanical flower animation

- [Why a zero splat budget still drew a church](notes/splat-lcc2-threejs-maxpoints.md) · [Digital Garden](https://digitalgarden.si/blog/splat-lcc2-threejs-maxpoints/)
- [42,580 more splats filled gaps but barely changed the outer edge](notes/splat-texmesh2gs-trex-spark.md) · [Digital Garden](https://digitalgarden.si/blog/splat-texmesh2gs-trex-spark/)
- [Why two 500,000-splat files differed by 42 MB](notes/splat-colmapview-webgpu-brush.md) · [Digital Garden](https://digitalgarden.si/blog/splat-colmapview-webgpu-brush/)
- [What a still frame hides on a splatted T-Rex](notes/splat-r188-480p-filter.md) · [Digital Garden](https://digitalgarden.si/blog/splat-r188-480p-filter/)
- [When two point budgets load the same mountain in Three.js](notes/splat-lcc2-budget-thresholds.md) · [Digital Garden](https://digitalgarden.si/blog/splat-lcc2-budget-thresholds/)
- [The fingerprints that didn't make it into my GLB](notes/procedural-clay-garden-threejs.md) · [Digital Garden](https://digitalgarden.si/blog/procedural-clay-garden-threejs/)
- [To check a stop-motion export, look between the keys](notes/blender-glb-step-animation.md) · [Digital Garden](https://digitalgarden.si/blog/blender-glb-step-animation/)
- [The stopwatch that made fileBytes look faster](notes/splat-spz-url-filebytes.md) · [Digital Garden](https://digitalgarden.si/blog/splat-spz-url-filebytes/)
- [The second T-Rex left. Why were the buffers still full?](notes/splat-spark-trim-accumulators.md) · [Digital Garden](https://digitalgarden.si/blog/splat-spark-trim-accumulators/)
- [A correct splat count hid 22,483 pixel errors](notes/splat-spark-25-sog-v3.md) · [Digital Garden](https://digitalgarden.si/blog/splat-spark-25-sog-v3/)
- [How a comet lost its tail in a 132-byte GLB](notes/blender-smear-lab-threejs-glb.md) · [Digital Garden](https://digitalgarden.si/blog/blender-smear-lab-threejs-glb/)
- [A shadow under a T-Rex left one question open](notes/splat-typegpu-kit-shadows.md) · [Digital Garden](https://digitalgarden.si/blog/splat-typegpu-kit-shadows/)
- [One pixel of motion on a 1.59M-splat T-Rex](notes/splat-threejs-r188-antialiasing.md) · [Digital Garden](https://digitalgarden.si/blog/splat-threejs-r188-antialiasing/)
- [A closed ring can hide 904 reversed UV triangles](notes/procedural-ring-houdini-retopology-uv.md) · [Digital Garden](https://digitalgarden.si/blog/procedural-ring-houdini-retopology-uv/)
- [The missing 17 pixels between two GLB keys](notes/blender-skinned-vs-morph-glb.md) · [Digital Garden](https://digitalgarden.si/blog/blender-skinned-vs-morph-glb/)
- [A moving T-Rex with a frozen shadow](notes/houdini-trex-tail-shadow.md) · [Digital Garden](https://digitalgarden.si/blog/houdini-trex-tail-shadow/)

- [SOG palettes under 8 MB and 8 MiB](notes/blender-sog-palette.md) · [Digital Garden](https://digitalgarden.si/blog/blender-sog-palette/)

- [SkySplat memory after growth stops](notes/blender-skysplat-memory.md) · [Digital Garden](https://digitalgarden.si/blog/blender-skysplat-memory/)

- [Blender SOG crop](notes/blender-sog-crop.md) · [Digital Garden](https://digitalgarden.si/blog/blender-sog-crop/)

- [The missing petal](notes/procedural-flower-petal-projection.md) · [Digital Garden](https://digitalgarden.si/blog/procedural-flower-petal-projection/)

## Nano Banana 3 depth maps and MoGe-2

- [Nano Banana 3 depth maps and MoGe-2](notes/nano-banana-3-depth-normal-maps.md) · [Digital Garden](https://digitalgarden.si/blog/nano-banana-3-depth-normal-maps/)

## Three desktop field tests · 7 December 2026

- [Blender 5.3 SkySplat video training](notes/blender-skysplat-video-training.md) · [English original](https://digitalgarden.si/blog/blender-skysplat-video-training/)
- [Remotion Gaussian-splat garden walkthrough](notes/splat-walkthrough-remotion-garden.md) · [English original](https://digitalgarden.si/blog/splat-walkthrough-remotion-garden/)
- [Kimodo text to motion in Houdini 22](notes/text-to-motion-houdini.md) · [English original](https://digitalgarden.si/blog/text-to-motion-houdini/)

## Houdini COPs Paint 3D

[English summary](notes/houdini-copernicus-paint-3d.md) · [Original and reproduction files](https://digitalgarden.si/blog/houdini-copernicus-paint-3d/)

## Houdini Copernicus NCA bark study

[English summary](notes/houdini-copernicus-nca-bark.md) · [中文摘要](notes/houdini-copernicus-nca-bark.zh-CN.md) · [Original](https://digitalgarden.si/blog/houdini-copernicus-nca-bark/)

## Three.js procedural tree and forest LOD · 2 December 2026

[Desktop field note](notes/threejs-procedural-tree.md) · [Original study](https://digitalgarden.si/blog/threejs-procedural-tree/)

## Four Houdini workbook studies · 2 December 2026

- [Reading two animations from one Houdini data texture](notes/houdini-ad-board-data-texture.md) · [Original study](https://digitalgarden.si/blog/houdini-ad-board-data-texture/)
- [What changes when a Houdini dust flipbook gets twice as wide?](notes/houdini-pyro-dust-flipbook-threejs.md) · [Original study](https://digitalgarden.si/blog/houdini-pyro-dust-flipbook-threejs/)
- [How a cable crosses a step with every vertex above the surface](notes/houdini-cable-hda-anchors-collision.md) · [Original study](https://digitalgarden.si/blog/houdini-cable-hda-anchors-collision/)
- [Point Deform can move a Gaussian splat without turning it](notes/houdini-animated-gaussian-splats-point-deform.md) · [Original study](https://digitalgarden.si/blog/houdini-animated-gaussian-splats-point-deform/)

## Three.js terrain tile LOD · 28 November 2026

[Study summary](notes/houdini-terrain-tile-lod-threejs.md) · [Read the original experiment, method and full tables](https://digitalgarden.si/blog/houdini-terrain-tile-lod-threejs/)

## Three.js procedural terrain · 25 November 2026

[Study summary](notes/procedural-terrain-in-threejs.md) · [Full desktop experiment and lab](https://digitalgarden.si/blog/procedural-terrain-in-threejs/)

## TypeGPU Kit vs Three.js WebGPU · 24 November 2026

[Study summary](notes/typegpu-vs-threejs-webgpu.md) · [Full study and lab](https://digitalgarden.si/blog/typegpu-vs-threejs-webgpu/)

## Independent baked lamps in Three.js — 21 November 2026

[Study summary](notes/threejs-lightmap-lamp-toggle.md) · [Full experiment and runnable lab](https://digitalgarden.si/blog/threejs-lightmap-lamp-toggle/)

## Houdini diffraction foil — 19 November 2026

[The foil and scanline comparison](notes/threejs-holographic-foil-material.md) · [Full study and runnable lab](https://digitalgarden.si/blog/threejs-holographic-foil-material/)

## WebGPU plant path tracing — 18 November 2026

[The compilation and lighting experiment](notes/threejs-webgpu-path-tracing.md) · [Full study and runnable lab](https://digitalgarden.si/blog/threejs-webgpu-path-tracing/)

## Houdini 22 workbook and single-image reconstruction

- [Machine learning workbook](notes/houdini-22-machine-learning-workbook.md) · [Digital Garden](https://digitalgarden.si/blog/houdini-22-machine-learning-workbook/)
- [MoGe-2 and SHARP camera test](notes/houdini-moge2-sharp-single-image-gsplats.md) · [Digital Garden](https://digitalgarden.si/blog/houdini-moge2-sharp-single-image-gsplats/)

## Lavender porting study — 17 November 2026

[Renderer and attribute checks](notes/pixijs-3d-vs-threejs-webgpu.md) · [Full study and runnable kit](https://digitalgarden.si/blog/pixijs-3d-vs-threejs-webgpu/)

## Meshlet desktop experiment — 16 November 2026

- [Three integration checks](notes/threejs-meshlets-cluster-lod.md) · [Full original method and data](https://digitalgarden.si/blog/threejs-meshlets-cluster-lod/)

## FLIP bubble experiment — 13 November 2026

- [Short companion and limitations](notes/houdini-flip-deforming-bubbles.md) · [Full original method, VEX and data](https://digitalgarden.si/blog/houdini-flip-deforming-bubbles/)

## Idol image-to-splat desktop study — 13 November 2026

- [Image to Gaussian Splat on a 16GB GPU: Idol and Three.js Tested](notes/image-to-gaussian-splat-threejs.md) · [Original article and data](https://digitalgarden.si/blog/image-to-gaussian-splat-threejs/)

## Blender 5.3 splat import and export study — 12 November 2026

- [Blender 5.3 Gaussian Splats: Import, Crop and Export Tested](notes/blender-5-3-gaussian-splats-threejs.md) · [Original article and data](https://digitalgarden.si/blog/blender-5-3-gaussian-splats-threejs/)

## Three.js and Unreal desktop delivery study — 11 November 2026

- [Three.js vs Unreal Engine for Web 3D: Which Should You Ship in the Browser?](notes/threejs-vs-unreal-engine-web.md) · [Original article and data](https://digitalgarden.si/blog/threejs-vs-unreal-engine-web/)

## Three.js exploded-view experiment — 9 November 2026

- [Three.js Exploded View: Explode a Real Multi-Part GLB (and What It Costs in Draw Calls)](notes/threejs-exploded-view.md) · [Original article and data](https://digitalgarden.si/blog/threejs-exploded-view/)

## Splat formats, desktop viewers and USDZ — 5 November 2026

- [SPZ vs SOG vs PLY: Five Exports of One Gaussian Splat Garden](notes/spz-vs-sog-vs-ply-gaussian-splat-formats.md) · [Original article and data](https://digitalgarden.si/blog/spz-vs-sog-vs-ply-gaussian-splat-formats/)
- [Houdini GLB to USDZ with Blender, Three.js and Three-Live](notes/threejs-glb-to-usdz-desktop.md) · [Original article and data](https://digitalgarden.si/blog/threejs-glb-to-usdz-desktop/)
- [Gaussian Splat Viewers on Desktop: PLY, SOG and SPZ](notes/gaussian-splat-viewers-desktop.md) · [Original article and data](https://digitalgarden.si/blog/gaussian-splat-viewers-desktop/)
- [Brush vs Spirula Studio on Windows with the Same Posed Garden](notes/brush-vs-spirula-gaussian-splatting-windows.md) · [Original article and data](https://digitalgarden.si/blog/brush-vs-spirula-gaussian-splatting-windows/)

## Splat rendering, synthetic training and river masks — 4 November 2026

- [Three.js Gaussian Splats: Gaussian-Splat-Lite, Spark and Radix on One Desktop](notes/threejs-gaussian-splat-renderer-comparison.md) · [Original article and data](https://digitalgarden.si/blog/threejs-gaussian-splat-renderer-comparison/?utm_source=github&utm_medium=referral&utm_campaign=showcase)
- [Procedural Gaussian Splatting in Houdini: Six Fits Without Photos](notes/houdini-procedural-gaussian-splatting.md) · [Original article and data](https://digitalgarden.si/blog/houdini-procedural-gaussian-splatting/?utm_source=github&utm_medium=referral&utm_campaign=showcase)
- [A Mountain River in Unreal PCG: Testing a Houdini Erosion Mask](notes/houdini-erosion-masks-unreal-pcg.md) · [Original article and data](https://digitalgarden.si/blog/houdini-erosion-masks-unreal-pcg/?utm_source=github&utm_medium=referral&utm_campaign=showcase)

## Procedural Three.js assets versus GLB — 3 November 2026

Three Polyfork assets and 148 local navigations separate payload size, first GPU completion, instanced submissions, CPU copies and rebuilds. Seven tables, four figures and a 183-file reproduction package retain the third-party license and desktop-only limits. The production garden was not migrated. The collection now has 39 English field notes.

- [Procedural Three.js Assets vs GLB: 148 Local Navigations, Measured](notes/procedural-threejs-assets-vs-glb.md) · [Original article and data](https://digitalgarden.si/blog/procedural-threejs-assets-vs-glb/?utm_source=github&utm_medium=referral&utm_campaign=showcase)

## TRELLIS.2 generation, memory and GLB study — 2 November 2026

24 generations reached the requested grid;23 native files were written. The device-not-ready failure, single late Windows shared-memory snapshot,21 derived normal corrections,24 browser starts and 255-entry archive are retained. Completion does not establish a pure 16GB-local-VRAM fit. At that release, the collection had 38 English field notes.

- [TRELLIS.2 on a 16GB RTX 5070 Ti: 24 Runs, GLB Export and Shared Memory](notes/trellis-2-16gb-vram-rtx-5070-ti.md) · [Original article and data](https://digitalgarden.si/blog/trellis-2-16gb-vram-rtx-5070-ti/?utm_source=github&utm_medium=referral&utm_campaign=showcase)

## Local VEX and native GSplats studies — 2 November 2026

60 frozen VEX trials and 156 unedited outputs; a native Houdini 22 Karma plant fit, PLY/SPZ transfer and 12 browser starts. Failed setups, color differences, bounded claims and 101/213-file reproduction archives are retained. At that release, the collection had 37 English field notes.

- [Ollama in Houdini: 60 VEX Tests on a 16GB RTX 5070 Ti](notes/local-llm-houdini-ollama-vex.md) · [Original article and data](https://digitalgarden.si/blog/local-llm-houdini-ollama-vex/?utm_source=github&utm_medium=referral&utm_campaign=showcase)
- [Houdini 22 Gaussian Splats to Three.js: A Native Export Test](notes/houdini-22-gaussian-splats-threejs.md) · [Original article and data](https://digitalgarden.si/blog/houdini-22-gaussian-splats-threejs/?utm_source=github&utm_medium=referral&utm_campaign=showcase)

## Copernicus baking and GLB study — 2 November 2026

Nine native bakes, 18 browser starts, PNG/KTX2 payloads and native export problems. The untouched GLB, separate corrected copy, failed controls and 145-file reproduction archive are retained. This is an owned opaque mesh-leaf fixture, not a production migration. At that release, the collection had 35 English field notes.

- [Houdini Copernicus to GLB: Nine Bakes and 18 Browser Starts](notes/houdini-copernicus-bake-glb-threejs.md) · [Original article and data](https://digitalgarden.si/blog/houdini-copernicus-bake-glb-threejs/?utm_source=github&utm_medium=referral&utm_campaign=showcase)

## compileAsync desktop study — 1 November 2026

40 fresh-profile starts on WebGPU and the forced WebGL2 fallback, four final coverage/target-scene controls and full data. Precompile duration, GPU completion and thresholded long tasks remain separate. This is an independent 48-tree fixture, not a production migration. At that release, the collection had 34 English field notes.

- [Three.js r187 compileAsync: 40 Desktop Starts, Measured](notes/threejs-compileasync-webgpu-first-frame-stutter.md) · [Original article and data](https://digitalgarden.si/blog/threejs-compileasync-webgpu-first-frame-stutter/?utm_source=github&utm_medium=referral&utm_campaign=showcase)

## Spark Radix desktop study — 31 October 2026

54 trials across three paths and 0.5M–5M owned synthetic SH0 splats, with the 60 Hz ceiling, asynchronous sort delay, graphics API captures, format failures and reproducible data. At that release, the collection had 33 English field notes.

- [Spark Radix vs Spark 2.3.1: What a 5M-Splat Desktop Test Shows](notes/spark-radix-vs-spark-webgpu-benchmark.md) · [Original article and data](https://digitalgarden.si/blog/spark-radix-vs-spark-webgpu-benchmark/?utm_source=github&utm_medium=referral&utm_campaign=showcase)

## Post-processing study — 28 October 2026

192 desktop trials of Three.js post-processing, with GPU timings, image controls, repeat ranges and a reproduction archive. At that release, the collection had 32 English field notes.

- [Three.js Post-Processing: 192 Desktop Trials Beyond the FPS Counter](notes/threejs-postprocessing-cost-per-pass.md) · [Original article and data](https://digitalgarden.si/blog/threejs-postprocessing-cost-per-pass/?utm_source=github&utm_medium=referral&utm_campaign=showcase)

## Shared wind study — 27 October 2026

54 trials of shared grass and tree wind, with raw data, charts, animation, reproduction files and Codex disclosure. At that release, the collection had 31 English field notes.

- [Three.js WebGPU Grass Wind: One Field, 54 Desktop Trials](notes/threejs-webgpu-grass-wind-field.md) · [Original](https://digitalgarden.si/blog/threejs-webgpu-grass-wind-field/?utm_source=github&utm_medium=referral&utm_campaign=showcase)

## Three desktop studies — 26 October 2026

132 loading trials, 21 Houdini processes and 24 vegetation trials. These three full notes include raw results, reproduction downloads, Codex disclosure and explicit test limits. At the time of that release, the collection contained 30 public English notes.

- [Draco vs Meshopt and KTX2: 132 Loading Trials in Three.js](notes/draco-vs-meshopt-ktx2-benchmark.md) · [Original](https://digitalgarden.si/blog/draco-vs-meshopt-ktx2-benchmark/?utm_source=github&utm_medium=referral&utm_campaign=showcase)
- [RTX 5070 Ti in Houdini 22: Karma, Vellum and a Small Dense Pyro Test](notes/rtx-5070-ti-houdini-benchmark.md) · [Original](https://digitalgarden.si/blog/rtx-5070-ti-houdini-benchmark/?utm_source=github&utm_medium=referral&utm_campaign=showcase)
- [1,600 Trees in Three.js: Mesh LOD and 8/16-View Impostors Measured](notes/threejs-webgpu-vegetation-lod.md) · [Original](https://digitalgarden.si/blog/threejs-webgpu-vegetation-lod/?utm_source=github&utm_medium=referral&utm_campaign=showcase)

## Complete field notes — 25 October 2026

The 27 articles below reproduce the public Digital Garden notes, with original dates, measurements, AI-assisted disclosure and test limitations. Each identifies its original website URL. Images and reproduction packages remain linked to their published sources. The garden runtime and source-asset rights remain unchanged.

| Original date | Article | Website |
| --- | --- | --- |
| 2026-10-25 | [Three.js Terrain Scatter: Fix Floating, Then Fix Clumping](notes/threejs-scatter-objects-uneven-terrain.md) | [Original](https://digitalgarden.si/blog/threejs-scatter-objects-uneven-terrain/?utm_source=github&utm_medium=referral&utm_campaign=showcase) |
| 2026-10-24 | [Spirula Studio to Three.js: An Official Garden Sample Test](notes/spirula-studio-garden-splat-threejs.md) | [Original](https://digitalgarden.si/blog/spirula-studio-garden-splat-threejs/?utm_source=github&utm_medium=referral&utm_campaign=showcase) |
| 2026-10-24 | [Three.js GLB Loading: Cache, Decode and the First GPU Frame](notes/threejs-glb-loading-cache-first-frame.md) | [Original](https://digitalgarden.si/blog/threejs-glb-loading-cache-first-frame/?utm_source=github&utm_medium=referral&utm_campaign=showcase) |
| 2026-10-24 | [MuTracer with a Houdini Plant: Colors, Alpha, Instances and 64 Samples](notes/mutracer-houdini-plant-path-tracing.md) | [Original](https://digitalgarden.si/blog/mutracer-houdini-plant-path-tracing/?utm_source=github&utm_medium=referral&utm_campaign=showcase) |
| 2026-10-24 | [Houdini vs Geometry Nodes: Exporting the Same Plant Data](notes/houdini-vs-geometry-nodes-plant-export.md) | [Original](https://digitalgarden.si/blog/houdini-vs-geometry-nodes-plant-export/?utm_source=github&utm_medium=referral&utm_campaign=showcase) |
| 2026-10-23 | [SimReady USD to GLB: Blender and Houdini Export Traps, Tested in WebGPU](notes/simready-usd-to-glb-threejs-webgpu.md) | [Original](https://digitalgarden.si/blog/simready-usd-to-glb-threejs-webgpu/?utm_source=github&utm_medium=referral&utm_campaign=showcase) |
| 2026-10-23 | [Houdini Assets vs Runtime Geometry: slop-newyork and My Garden, Profiled](notes/houdini-vs-code-procedural-threejs-slop-newyork.md) | [Original](https://digitalgarden.si/blog/houdini-vs-code-procedural-threejs-slop-newyork/?utm_source=github&utm_medium=referral&utm_campaign=showcase) |
| 2026-10-22 | [I Tested img2interior with Codex: A Room and a 95 MB Runtime](notes/img2interior-codex-threejs-garden.md) | [Original](https://digitalgarden.si/blog/img2interior-codex-threejs-garden/?utm_source=github&utm_medium=referral&utm_campaign=showcase) |
| 2026-10-21 | [Rendering an Interactive 3D Garden in Three.js: WebGPU, Plants, Formats and Splats](notes/threejs-3d-garden-rendering.md) | [Original](https://digitalgarden.si/blog/threejs-3d-garden-rendering/?utm_source=github&utm_medium=referral&utm_campaign=showcase) |
| 2026-10-21 | [Viggle JST-2 SPZ in Three.js: A Free PINOC Garden Test](notes/viggle-jst2-spz-threejs-garden.md) | [Original](https://digitalgarden.si/blog/viggle-jst2-spz-threejs-garden/?utm_source=github&utm_medium=referral&utm_campaign=showcase) |
| 2026-10-20 | [Houdini USD vs glTF: A Two-Plant Three.js Test](notes/houdini-usd-vs-gltf-threejs.md) | [Original](https://digitalgarden.si/blog/houdini-usd-vs-gltf-threejs/?utm_source=github&utm_medium=referral&utm_campaign=showcase) |
| 2026-10-20 | [Three.js WebGPU vs WebGL: Testing 1,000 Instanced Plants](notes/threejs-webgpu-vs-webgl-instanced-plants.md) | [Original](https://digitalgarden.si/blog/threejs-webgpu-vs-webgl-instanced-plants/?utm_source=github&utm_medium=referral&utm_campaign=showcase) |
| 2026-10-20 | [Spark vs GaussianSplats3D vs Native Three.js: An Integration Test](notes/spark-vs-gaussiansplats3d-threejs.md) | [Original](https://digitalgarden.si/blog/spark-vs-gaussiansplats3d-threejs/?utm_source=github&utm_medium=referral&utm_campaign=showcase) |
| 2026-10-20 | [Claude Code vs Codex: One Reproducible Three.js Wind Task](notes/claude-code-vs-codex-threejs.md) | [Original](https://digitalgarden.si/blog/claude-code-vs-codex-threejs/?utm_source=github&utm_medium=referral&utm_campaign=showcase) |
| 2026-10-20 | [Meshy Free to Houdini: Testing the Download and Cleanup Path](notes/meshy-3d-agent-houdini-cleanup.md) | [Original](https://digitalgarden.si/blog/meshy-3d-agent-houdini-cleanup/?utm_source=github&utm_medium=referral&utm_campaign=showcase) |
| 2026-10-19 | [How I Built a WebGPU 3D Garden with Houdini and Three.js](notes/webgpu-garden-houdini-threejs.md) | [Original](https://digitalgarden.si/blog/webgpu-garden-houdini-threejs/?utm_source=github&utm_medium=referral&utm_campaign=showcase) |
| 2026-10-19 | [Gaussian Splats in Three.js: Native Renderer and Spark Tested](notes/gaussian-splats-threejs.md) | [Original](https://digitalgarden.si/blog/gaussian-splats-threejs/?utm_source=github&utm_medium=referral&utm_campaign=showcase) |
| 2026-10-19 | [Houdini to Unreal with USD: A Tested Stage, HDA and Material Pipeline](notes/houdini-unreal-usd.md) | [Original](https://digitalgarden.si/blog/houdini-unreal-usd/?utm_source=github&utm_medium=referral&utm_campaign=showcase) |
| 2026-10-19 | [Procedural Plants for the Web: Houdini Geometry and Wind Data](notes/houdini-procedural-plants-realtime-web.md) | [Original](https://digitalgarden.si/blog/houdini-procedural-plants-realtime-web/?utm_source=github&utm_medium=referral&utm_campaign=showcase) |
| 2026-10-19 | [Houdini to Three.js: Testing glTF Compression and Instancing](notes/houdini-gltf-threejs-optimization.md) | [Original](https://digitalgarden.si/blog/houdini-gltf-threejs-optimization/?utm_source=github&utm_medium=referral&utm_campaign=showcase) |
| 2026-10-19 | [ComfyUI 3D Workflow: From a Million-Triangle Draft to a DCC-Tested Prop](notes/comfyui-3d-workflow.md) | [Original](https://digitalgarden.si/blog/comfyui-3d-workflow/?utm_source=github&utm_medium=referral&utm_campaign=showcase) |
| 2026-10-19 | [OpenUSD for Artists: A First Stage Tested in Houdini Solaris](notes/openusd-pipeline-beginners.md) | [Original](https://digitalgarden.si/blog/openusd-pipeline-beginners/?utm_source=github&utm_medium=referral&utm_campaign=showcase) |
| 2026-10-19 | [Houdini ML Volume Upres for Pyro: Pretrained Models and a Real Training Run](notes/houdini-ml-volume-upres-pyro.md) | [Original](https://digitalgarden.si/blog/houdini-ml-volume-upres-pyro/?utm_source=github&utm_medium=referral&utm_campaign=showcase) |
| 2026-10-18 | [I Tested machine-skill with Codex: Two Three.js Pump Simulations](notes/codex-machine-skill-threejs.md) | [Original](https://digitalgarden.si/blog/codex-machine-skill-threejs/?utm_source=github&utm_medium=referral&utm_campaign=showcase) |
| 2026-10-16 | [OpenUSD in Three.js: A Houdini Solaris Test of USD Web Viewer](notes/openusd-threejs-usd-web-viewer.md) | [Original](https://digitalgarden.si/blog/openusd-threejs-usd-web-viewer/?utm_source=github&utm_medium=referral&utm_campaign=showcase) |
| 2026-10-14 | [Google Gemini 4 Argon for Three.js: What Community Tests Actually Show](notes/gemini-4-argon-threejs.md) | [Original](https://digitalgarden.si/blog/gemini-4-argon-threejs/?utm_source=github&utm_medium=referral&utm_campaign=showcase) |
| 2026-10-14 | [Claude Code for 3D Artists: A Real Houdini Pipeline Setup](notes/claude-code-for-3d.md) | [Original](https://digitalgarden.si/blog/claude-code-for-3d/?utm_source=github&utm_medium=referral&utm_campaign=showcase) |

## New measurements — 21 October 2026

- [Plant instancing benchmark: 1k, 10k and 100k plants](https://digitalgarden.si/benchmarks/threejs-webgpu-vs-webgl-instancing/?utm_source=github&utm_medium=referral&utm_campaign=showcase): five-repeat desktop matrix with CSV/JSON, explicit failures and a reproduction harness. The measurement data and chart are CC BY 4.0; no physical-phone results are claimed.
- [Free PINOC SPZ in Three.js](https://digitalgarden.si/blog/viggle-jst2-spz-threejs-garden/?utm_source=github&utm_medium=referral&utm_campaign=showcase): one generated garden tested with native WebGPU, native WebGL2 fallback and Spark. Includes actual loading/occlusion checks and the recorded Spark/WebGPURenderer initialization failure.

[Machine-readable benchmark summary](https://digitalgarden.si/benchmarks/data/threejs-instancing-v1-summary.json)

## Tested pipeline notes — 20 October 2026

Five new tests include original measurements, reproducible downloads and explicit failure/compatibility limits. These are bounded workstation and pipeline cases, not universal tool rankings.

- [Three.js WebGPU vs WebGL: 1,000 plants](https://digitalgarden.si/blog/threejs-webgpu-vs-webgl-instanced-plants/?utm_source=github&utm_medium=referral&utm_campaign=showcase)
- [Houdini USD vs glTF: browser feature checks](https://digitalgarden.si/blog/houdini-usd-vs-gltf-threejs/?utm_source=github&utm_medium=referral&utm_campaign=showcase)
- [Claude Code vs Codex: one paired Three.js task](https://digitalgarden.si/blog/claude-code-vs-codex-threejs/?utm_source=github&utm_medium=referral&utm_campaign=showcase)
- [Meshy Free to Houdini: the actual download and cleanup](https://digitalgarden.si/blog/meshy-3d-agent-houdini-cleanup/?utm_source=github&utm_medium=referral&utm_campaign=showcase)
- [Spark vs GaussianSplats3D vs native Three.js](https://digitalgarden.si/blog/spark-vs-gaussiansplats3d-threejs/?utm_source=github&utm_medium=referral&utm_campaign=showcase)

[Data and reproduction packages](https://digitalgarden.si/marketing/research/comparisons-20261020/results-2026-10-20.json)

## MCP notes for AI assistants

Digital Garden also provides a public, read-only MCP endpoint (Streamable HTTP, no authentication):

`https://mcp.digitalgarden.si/mcp`

Tools: `search_articles`, `get_article`, `list_topics`, `list_recent_articles`. Search or read Alicia’s English and Chinese notes on Houdini, three.js/WebGPU, glTF, OpenUSD and AI workflows, with canonical source URLs for citation.

[Connection guide and examples](https://digitalgarden.si/agents/?utm_source=github&utm_medium=referral&utm_campaign=showcase) · [Technical blog](https://digitalgarden.si/blog/?utm_source=github&utm_medium=referral&utm_campaign=showcase)

This repository contains showcase documentation. The hosted MCP service is remote-only; this repository does not contain an installable server package.

## Sharing and commercial use

Personal exploration is free. For sharing your captures, credit **Digital Garden by Alicia** and link to **https://digitalgarden.si/**. Winter clips containing the snow recording also need its third-party attribution; see the [usage guide](https://digitalgarden.si/terms/) and [credits](https://digitalgarden.si/credits/).

Commercial website licensing and custom garden commissions are available by inquiry. Scope and third-party rights are described on the [licensing](https://digitalgarden.si/licensing/?utm_source=github&utm_medium=referral&utm_campaign=showcase) and [custom garden](https://digitalgarden.si/custom-gardens/?utm_source=github&utm_medium=referral&utm_campaign=showcase) pages.

This repository presents the artwork and links to the live experience. It does not distribute the garden runtime, plant source files or an open-source license for those materials. See [rights and sources](RIGHTS.md).

**Official website:** [digitalgarden.si](https://digitalgarden.si/?utm_source=github&utm_medium=referral&utm_campaign=showcase) · **Artist:** [Alicia](https://digitalgarden.si/about/?utm_source=github&utm_medium=referral&utm_campaign=showcase)
