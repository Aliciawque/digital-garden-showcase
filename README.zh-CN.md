# 数字花园 · Digital Garden by Alicia

Alicia 创作的免费 3D 互动花卉作品。打开浏览器，探索四季与昼夜，聆听自然声，调整光线和植物颜色，再拍一张花卉照片或一段短片。

**[走进数字花园](https://digitalgarden.si/zh/?utm_source=github&utm_medium=referral&utm_campaign=showcase)** · [English](README.md) · [体验介绍](https://digitalgarden.si/zh/virtual-garden/?utm_source=github&utm_medium=referral&utm_campaign=showcase)

![数字花园中金色的秋日麦穗与花卉](https://digitalgarden.si/marketing/autumn.jpg)

## 可以做什么

- 探索春夏秋冬，切换白天与夜晚。
- 靠近一朵花，改变风力、颜色与光线。
- 选择画幅与焦点，拍摄照片或录制最长 10 秒的短片。
- 保存文件，或在支持的浏览器里通过系统面板分享文件。
- 无需注册或安装。偏好保存在当前设备，拍摄文件由你决定何时分享。

这里的“数字花园”是一件可探索的植物艺术作品，与同名的知识库、笔记网站概念不同。

## 植物如何来到网页

植物由 Alicia 在 Houdini 中制作，再以 GLB 资源交给 Three.js 场景，通过实例化组成花野。风摆、光线和镜头可实时交互，渲染提供 WebGPU 与 WebGL2 兼容模式。

手机上呈现一小片圆形花丛，单指水平环绕 360 度，双指在 1–5 倍间缩放，平移限制在花丛附近。加载与流畅度取决于设备和浏览器，声音需要手势开启。

[阅读双语创作手记](https://digitalgarden.si/zh/about/?utm_source=github&utm_medium=referral&utm_campaign=showcase#making-of) · [手势、声音与拍摄指南](https://digitalgarden.si/zh/guide/?utm_source=github&utm_medium=referral&utm_campaign=showcase)

## 机械花苞动画

- [点数预算设为零，山坡上怎么还有座教堂？](notes/splat-lcc2-threejs-maxpoints.md) · [官网中文原文](https://digitalgarden.si/zh/blog/splat-lcc2-threejs-maxpoints/)
- [霸王龙多了 42,580 个高斯点，外缘只少了一个像素](notes/splat-texmesh2gs-trex-spark.md) · [官网中文原文](https://digitalgarden.si/zh/blog/splat-texmesh2gs-trex-spark/)
- [同样 50 万个高斯点，为什么两个 PLY 相差 42 MB？](notes/splat-colmapview-webgpu-brush.md) · [官网中文原文](https://digitalgarden.si/zh/blog/splat-colmapview-webgpu-brush/)
- [加载 SPZ，秒表晚按了一步就选错了方案](notes/splat-spz-url-filebytes.md) · [官网中文原文](https://digitalgarden.si/zh/blog/splat-spz-url-filebytes/)
- [霸王龙移走了，缓冲区为什么还占着？](notes/splat-spark-trim-accumulators.md) · [官网中文原文](https://digitalgarden.si/zh/blog/splat-spark-trim-accumulators/)
- [点数一个没少，霸王龙背上为什么多了一圈毛？](notes/splat-spark-25-sog-v3.md) · [官网中文原文](https://digitalgarden.si/zh/blog/splat-spark-25-sog-v3/)
- [小彗星的尾巴，为什么导出 GLB 后就消失了？](notes/blender-smear-lab-threejs-glb.md) · [官网中文原文](https://digitalgarden.si/zh/blog/blender-smear-lab-threejs-glb/)
- [有影子就说明遮挡正确吗？我给霸王龙加了一块挡板](notes/splat-typegpu-kit-shadows.md) · [官网中文原文](https://digitalgarden.si/zh/blog/splat-typegpu-kit-shadows/)
- [横移一个像素，看清霸王龙远景的变化](notes/splat-threejs-r188-antialiasing.md) · [官网中文原文](https://digitalgarden.si/zh/blog/splat-threejs-r188-antialiasing/)
- [闭合圆环里藏着 904 个 UV 反向三角形](notes/procedural-ring-houdini-retopology-uv.md) · [官网中文原文](https://digitalgarden.si/zh/blog/procedural-ring-houdini-retopology-uv/)
- [叶尖在关键帧之间短了 17 像素](notes/blender-skinned-vs-morph-glb.md) · [官网中文原文](https://digitalgarden.si/zh/blog/blender-skinned-vs-morph-glb/)
- [T-Rex 摆尾与投影](notes/houdini-trex-tail-shadow.md) · [官网中文原文](https://digitalgarden.si/zh/blog/houdini-trex-tail-shadow/)

- [SOG 调色板的两种文件预算](notes/blender-sog-palette.md) · [官网中文原文](https://digitalgarden.si/zh/blog/blender-sog-palette/)

- [SkySplat 三万步显存实测（英文）](notes/blender-skysplat-memory.md) · [官网英文原文](https://digitalgarden.si/blog/blender-skysplat-memory/)

- [Blender SOG 裁剪对照（英文）](notes/blender-sog-crop.md) · [官网英文原文](https://digitalgarden.si/blog/blender-sog-crop/)

- [消失的花瓣](notes/procedural-flower-petal-projection.md) · [数字花园](https://digitalgarden.si/zh/blog/procedural-flower-petal-projection/)

## Nano Banana 3 深度与法线同图实测

- [Nano Banana 3 深度与法线同图实测](notes/nano-banana-3-depth-normal-maps.md) · [Digital Garden](https://digitalgarden.si/zh/blog/nano-banana-3-depth-normal-maps/)

## 三篇桌面实测 · 2026-12-07

- [Blender 5.3 SkySplat 视频训练](notes/blender-skysplat-video-training.md) · [中文原文](https://digitalgarden.si/zh/blog/blender-skysplat-video-training/)
- [Remotion 高斯泼溅花园走查](notes/splat-walkthrough-remotion-garden.md) · [中文原文](https://digitalgarden.si/zh/blog/splat-walkthrough-remotion-garden/)
- [Houdini 22 Kimodo 文本生成动作](notes/text-to-motion-houdini.md) · [中文原文](https://digitalgarden.si/zh/blog/text-to-motion-houdini/)

## Houdini COPs Paint 3D 实测

[英文摘要](notes/houdini-copernicus-paint-3d.md) · [中文原文与复现包](https://digitalgarden.si/zh/blog/houdini-copernicus-paint-3d/)

## Houdini COPs 树皮纹理实测

[中文摘要](notes/houdini-copernicus-nca-bark.zh-CN.md) · [English summary](notes/houdini-copernicus-nca-bark.md) · [官网中文原文](https://digitalgarden.si/zh/blog/houdini-copernicus-nca-bark/)

## Three.js 程序化树木与森林 LOD · 2026-12-02

[英文实测摘要](notes/threejs-procedural-tree.md) · [官网英文原文](https://digitalgarden.si/blog/threejs-procedural-tree/)

## Three.js 分块地形 LOD · 2026-11-28

[实测摘要](notes/houdini-terrain-tile-lod-threejs.zh-CN.md) · [查看官网中文实测全文、方法与完整表格](https://digitalgarden.si/zh/blog/houdini-terrain-tile-lod-threejs/)

## Three.js 程序化地形 · 2026-11-25

[实测摘要](notes/procedural-terrain-in-threejs.md) · [官网中文原文与复现包](https://digitalgarden.si/zh/blog/procedural-terrain-in-threejs/)

## TypeGPU Kit 对比 Three.js WebGPU · 2026-11-24

[实测摘要](notes/typegpu-vs-threejs-webgpu.md) · [官网中文原文与复现包](https://digitalgarden.si/zh/blog/typegpu-vs-threejs-webgpu/)

## Three.js 分灯光照贴图 · 2026-11-21

[实测摘要](notes/threejs-lightmap-lamp-toggle.md) · [官网中文原文与复现包](https://digitalgarden.si/zh/blog/threejs-lightmap-lamp-toggle/)

## Three.js 衍射箔片 · 2026-11-19

[实测摘要](notes/threejs-holographic-foil-material.md) · [官网中文实测](https://digitalgarden.si/zh/blog/threejs-holographic-foil-material/)

## Three.js WebGPU 植物路径追踪 · 2026-11-18

[实测摘要](notes/threejs-webgpu-path-tracing.md) · [官网中文实测](https://digitalgarden.si/zh/blog/threejs-webgpu-path-tracing/)

## Houdini 22 机器学习与单图高斯实测

- [机器学习 13 课](notes/houdini-22-machine-learning-workbook.md) · [Digital Garden](https://digitalgarden.si/zh/blog/houdini-22-machine-learning-workbook/)
- [MoGe-2 与 SHARP 竖幅相机对照](notes/houdini-moge2-sharp-single-image-gsplats.md) · [Digital Garden](https://digitalgarden.si/zh/blog/houdini-moge2-sharp-single-image-gsplats/)

## 薰衣草移植实测 · 2026-11-17

[实测摘要](notes/pixijs-3d-vs-threejs-webgpu.md) · [官网中文结果](https://digitalgarden.si/zh/blog/pixijs-3d-vs-threejs-webgpu/)

## Meshlets 与逐簇 LOD 桌面实测 · 2026-11-16

- [简短摘要](notes/threejs-meshlets-cluster-lod.md) · [英文完整方法与原始数据](https://digitalgarden.si/blog/threejs-meshlets-cluster-lod/) · [中文实测摘要](https://digitalgarden.si/zh/blog/threejs-meshlets-cluster-lod/)

## FLIP 变形气泡实测摘要 · 2026-11-13

- [实验摘要与限制](notes/houdini-flip-deforming-bubbles.md) · [官网完整原文、VEX 与数据](https://digitalgarden.si/blog/houdini-flip-deforming-bubbles/)

## Idol 单图高斯泼溅桌面实测 · 2026-11-13

- [Image to Gaussian Splat on a 16GB GPU: Idol and Three.js Tested](notes/image-to-gaussian-splat-threejs.md) · [官网原文与数据](https://digitalgarden.si/blog/image-to-gaussian-splat-threejs/)

## Blender 5.3 泼溅导入与导出实测 · 2026-11-12

- [Blender 5.3 Gaussian Splats: Import, Crop and Export Tested](notes/blender-5-3-gaussian-splats-threejs.md) · [官网原文与数据](https://digitalgarden.si/blog/blender-5-3-gaussian-splats-threejs/)

## Three.js 与 Unreal 桌面选型实测 · 2026-11-11

- [Three.js vs Unreal Engine for Web 3D: Which Should You Ship in the Browser?](notes/threejs-vs-unreal-engine-web.md) · [官网原文与数据](https://digitalgarden.si/blog/threejs-vs-unreal-engine-web/)

## Three.js 爆炸图实测 · 2026-11-09

- [Three.js Exploded View: Explode a Real Multi-Part GLB (and What It Costs in Draw Calls)](notes/threejs-exploded-view.md) · [官网原文与数据](https://digitalgarden.si/blog/threejs-exploded-view/)

## 高斯格式、桌面查看器与 USDZ 实测 · 2026-11-05

- [SPZ vs SOG vs PLY: Five Exports of One Gaussian Splat Garden](notes/spz-vs-sog-vs-ply-gaussian-splat-formats.md) · [官网原文与数据](https://digitalgarden.si/blog/spz-vs-sog-vs-ply-gaussian-splat-formats/)
- [Houdini GLB to USDZ with Blender, Three.js and Three-Live](notes/threejs-glb-to-usdz-desktop.md) · [官网原文与数据](https://digitalgarden.si/blog/threejs-glb-to-usdz-desktop/)
- [Gaussian Splat Viewers on Desktop: PLY, SOG and SPZ](notes/gaussian-splat-viewers-desktop.md) · [官网原文与数据](https://digitalgarden.si/blog/gaussian-splat-viewers-desktop/)
- [Brush vs Spirula Studio on Windows with the Same Posed Garden](notes/brush-vs-spirula-gaussian-splatting-windows.md) · [官网原文与数据](https://digitalgarden.si/blog/brush-vs-spirula-gaussian-splatting-windows/)

## 高斯渲染、合成训练与河道遮罩实测 · 2026-11-04

- [Three.js Gaussian Splats: Gaussian-Splat-Lite, Spark and Radix on One Desktop](notes/threejs-gaussian-splat-renderer-comparison.md) · [官网原文与数据](https://digitalgarden.si/blog/threejs-gaussian-splat-renderer-comparison/?utm_source=github&utm_medium=referral&utm_campaign=showcase)
- [Procedural Gaussian Splatting in Houdini: Six Fits Without Photos](notes/houdini-procedural-gaussian-splatting.md) · [官网原文与数据](https://digitalgarden.si/blog/houdini-procedural-gaussian-splatting/?utm_source=github&utm_medium=referral&utm_campaign=showcase)
- [A Mountain River in Unreal PCG: Testing a Houdini Erosion Mask](notes/houdini-erosion-masks-unreal-pcg.md) · [官网原文与数据](https://digitalgarden.si/blog/houdini-erosion-masks-unreal-pcg/?utm_source=github&utm_medium=referral&utm_campaign=showcase)

## 程序化 Three.js 资产与 GLB 实测 · 2026-11-03

三项 Polyfork 资产、148 次本机导航，区分资源字节、首次 GPU 完成、实例化提交、CPU 复制与参数重建；七表、四图与 183 文件复现包。保留第三方许可与无真机手机测试的边界，未迁移生产花园。现共 39 篇英文实测/工作流笔记。

- [Procedural Three.js Assets vs GLB: 148 Local Navigations, Measured](notes/procedural-threejs-assets-vs-glb.md) · [官网原文与数据](https://digitalgarden.si/blog/procedural-threejs-assets-vs-glb/?utm_source=github&utm_medium=referral&utm_campaign=showcase)

## TRELLIS.2 生成、显存与 GLB 实测 · 2026-11-02

24次生成均达到指定分辨率，23份原生文件写出；保留device-not-ready失败、Windows共享显存单次快照、21个零法线派生修正、24次浏览器启动与255项复现包。不能据此声称纯16GB本地显存全流程适配。该次发布后共38篇英文实测/工作流笔记。

- [TRELLIS.2 on a 16GB RTX 5070 Ti: 24 Runs, GLB Export and Shared Memory](notes/trellis-2-16gb-vram-rtx-5070-ti.md) · [官网原文与数据](https://digitalgarden.si/blog/trellis-2-16gb-vram-rtx-5070-ti/?utm_source=github&utm_medium=referral&utm_campaign=showcase)

## 本地 VEX 与原生 GSplats 实测 · 2026-11-02

60 次冻结 VEX 测试、156 份未修改输出，以及 Houdini 22 原生 Karma 植物训练、PLY/SPZ 转换和 12 次浏览器启动。保留失败记录、色彩差异、适用范围与 101/213 文件复现包。该次发布后共37篇英文实测/工作流笔记。

- [Ollama in Houdini: 60 VEX Tests on a 16GB RTX 5070 Ti](notes/local-llm-houdini-ollama-vex.md) · [官网原文与数据](https://digitalgarden.si/blog/local-llm-houdini-ollama-vex/?utm_source=github&utm_medium=referral&utm_campaign=showcase)
- [Houdini 22 Gaussian Splats to Three.js: A Native Export Test](notes/houdini-22-gaussian-splats-threejs.md) · [官网原文与数据](https://digitalgarden.si/blog/houdini-22-gaussian-splats-threejs/?utm_source=github&utm_medium=referral&utm_campaign=showcase)

## Copernicus烘焙与GLB实测 · 2026-11-02

9次原生烘焙、18次浏览器启动、PNG/KTX2容量和原生导出问题。保留未修正GLB、独立修正副本、失败对照和145文件复现包；独立不透明网格叶片，未迁移生产花园。该次发布后共35篇英文实测/工作流笔记。

- [Houdini Copernicus to GLB: Nine Bakes and 18 Browser Starts](notes/houdini-copernicus-bake-glb-threejs.md) · [官网原文与数据](https://digitalgarden.si/blog/houdini-copernicus-bake-glb-threejs/?utm_source=github&utm_medium=referral&utm_campaign=showcase)

## compileAsync桌面实测 · 2026-11-01

40次fresh-profile启动、WebGPU与forceWebGL2、四项最终控制和原始数据。区分预编译、GPU完成与主线程长任务；独立48树夹具，未升级生产花园。该次发布后共34篇英文实测/工作流笔记。

- [Three.js r187 compileAsync: 40 Desktop Starts, Measured](notes/threejs-compileasync-webgpu-first-frame-stutter.md) · [官网原文与数据](https://digitalgarden.si/blog/threejs-compileasync-webgpu-first-frame-stutter/?utm_source=github&utm_medium=referral&utm_campaign=showcase)

## Spark Radix桌面实测 · 2026-10-31

54组、三条渲染路径、0.5M–5M自有合成SH0花坛；保留60Hz上限、排序延迟、图形API、格式失败与复现数据。该次发布后共33篇英文实测/工作流笔记。

- [Spark Radix vs Spark 2.3.1: What a 5M-Splat Desktop Test Shows](notes/spark-radix-vs-spark-webgpu-benchmark.md) · [官网原文与数据](https://digitalgarden.si/blog/spark-radix-vs-spark-webgpu-benchmark/?utm_source=github&utm_medium=referral&utm_campaign=showcase)

## 后处理实测 · 2026-10-28

新增192组Three.js后处理桌面试验，包含GPU时间、图像对照、重复范围、原始数据与复现包；现在该次发布后共32篇英文笔记。

- [Three.js Post-Processing: 192 Desktop Trials Beyond the FPS Counter](notes/threejs-postprocessing-cost-per-pass.md) · [官网原文](https://digitalgarden.si/blog/threejs-postprocessing-cost-per-pass/?utm_source=github&utm_medium=referral&utm_campaign=showcase)

## 统一风场实测 · 2026-10-27

新增54组草地与树木风场试验，包含原始数据、图表、动画、复现包和Codex辅助披露；该次发布后共31篇英文笔记。

- [Three.js WebGPU Grass Wind: One Field, 54 Desktop Trials](notes/threejs-webgpu-grass-wind-field.md) · [官网原文](https://digitalgarden.si/blog/threejs-webgpu-grass-wind-field/?utm_source=github&utm_medium=referral&utm_campaign=showcase)

## 三篇桌面实测 · 2026-10-26

新增 132 次加载、21 个 Houdini 进程和 24 组植被试验。英文全文包含原始结果、复现下载、Codex 辅助披露及未验证范围；该次发布后共 30 篇公开英文笔记。

- [Draco vs Meshopt and KTX2: 132 Loading Trials in Three.js](notes/draco-vs-meshopt-ktx2-benchmark.md) · [官网原文](https://digitalgarden.si/blog/draco-vs-meshopt-ktx2-benchmark/?utm_source=github&utm_medium=referral&utm_campaign=showcase)
- [RTX 5070 Ti in Houdini 22: Karma, Vellum and a Small Dense Pyro Test](notes/rtx-5070-ti-houdini-benchmark.md) · [官网原文](https://digitalgarden.si/blog/rtx-5070-ti-houdini-benchmark/?utm_source=github&utm_medium=referral&utm_campaign=showcase)
- [1,600 Trees in Three.js: Mesh LOD and 8/16-View Impostors Measured](notes/threejs-webgpu-vegetation-lod.md) · [官网原文](https://digitalgarden.si/blog/threejs-webgpu-vegetation-lod/?utm_source=github&utm_medium=referral&utm_campaign=showcase)

## 完整技术文章 · 2026-10-25

以下 27 篇为数字花园已公开英文文章的文档副本，保留原始日期、测量、AI 辅助披露和实验限制。每篇注明官网原文，图片及复现资料继续从官网读取。花园运行代码与原始资产的权利边界保持不变。

| 原始日期 | 文章 | 官网 |
| --- | --- | --- |
| 2026-10-25 | [Three.js Terrain Scatter: Fix Floating, Then Fix Clumping](notes/threejs-scatter-objects-uneven-terrain.md) | [原文](https://digitalgarden.si/blog/threejs-scatter-objects-uneven-terrain/?utm_source=github&utm_medium=referral&utm_campaign=showcase) |
| 2026-10-24 | [Spirula Studio to Three.js: An Official Garden Sample Test](notes/spirula-studio-garden-splat-threejs.md) | [原文](https://digitalgarden.si/blog/spirula-studio-garden-splat-threejs/?utm_source=github&utm_medium=referral&utm_campaign=showcase) |
| 2026-10-24 | [Three.js GLB Loading: Cache, Decode and the First GPU Frame](notes/threejs-glb-loading-cache-first-frame.md) | [原文](https://digitalgarden.si/blog/threejs-glb-loading-cache-first-frame/?utm_source=github&utm_medium=referral&utm_campaign=showcase) |
| 2026-10-24 | [MuTracer with a Houdini Plant: Colors, Alpha, Instances and 64 Samples](notes/mutracer-houdini-plant-path-tracing.md) | [原文](https://digitalgarden.si/blog/mutracer-houdini-plant-path-tracing/?utm_source=github&utm_medium=referral&utm_campaign=showcase) |
| 2026-10-24 | [Houdini vs Geometry Nodes: Exporting the Same Plant Data](notes/houdini-vs-geometry-nodes-plant-export.md) | [原文](https://digitalgarden.si/blog/houdini-vs-geometry-nodes-plant-export/?utm_source=github&utm_medium=referral&utm_campaign=showcase) |
| 2026-10-23 | [SimReady USD to GLB: Blender and Houdini Export Traps, Tested in WebGPU](notes/simready-usd-to-glb-threejs-webgpu.md) | [原文](https://digitalgarden.si/blog/simready-usd-to-glb-threejs-webgpu/?utm_source=github&utm_medium=referral&utm_campaign=showcase) |
| 2026-10-23 | [Houdini Assets vs Runtime Geometry: slop-newyork and My Garden, Profiled](notes/houdini-vs-code-procedural-threejs-slop-newyork.md) | [原文](https://digitalgarden.si/blog/houdini-vs-code-procedural-threejs-slop-newyork/?utm_source=github&utm_medium=referral&utm_campaign=showcase) |
| 2026-10-22 | [I Tested img2interior with Codex: A Room and a 95 MB Runtime](notes/img2interior-codex-threejs-garden.md) | [原文](https://digitalgarden.si/blog/img2interior-codex-threejs-garden/?utm_source=github&utm_medium=referral&utm_campaign=showcase) |
| 2026-10-21 | [Rendering an Interactive 3D Garden in Three.js: WebGPU, Plants, Formats and Splats](notes/threejs-3d-garden-rendering.md) | [原文](https://digitalgarden.si/blog/threejs-3d-garden-rendering/?utm_source=github&utm_medium=referral&utm_campaign=showcase) |
| 2026-10-21 | [Viggle JST-2 SPZ in Three.js: A Free PINOC Garden Test](notes/viggle-jst2-spz-threejs-garden.md) | [原文](https://digitalgarden.si/blog/viggle-jst2-spz-threejs-garden/?utm_source=github&utm_medium=referral&utm_campaign=showcase) |
| 2026-10-20 | [Houdini USD vs glTF: A Two-Plant Three.js Test](notes/houdini-usd-vs-gltf-threejs.md) | [原文](https://digitalgarden.si/blog/houdini-usd-vs-gltf-threejs/?utm_source=github&utm_medium=referral&utm_campaign=showcase) |
| 2026-10-20 | [Three.js WebGPU vs WebGL: Testing 1,000 Instanced Plants](notes/threejs-webgpu-vs-webgl-instanced-plants.md) | [原文](https://digitalgarden.si/blog/threejs-webgpu-vs-webgl-instanced-plants/?utm_source=github&utm_medium=referral&utm_campaign=showcase) |
| 2026-10-20 | [Spark vs GaussianSplats3D vs Native Three.js: An Integration Test](notes/spark-vs-gaussiansplats3d-threejs.md) | [原文](https://digitalgarden.si/blog/spark-vs-gaussiansplats3d-threejs/?utm_source=github&utm_medium=referral&utm_campaign=showcase) |
| 2026-10-20 | [Claude Code vs Codex: One Reproducible Three.js Wind Task](notes/claude-code-vs-codex-threejs.md) | [原文](https://digitalgarden.si/blog/claude-code-vs-codex-threejs/?utm_source=github&utm_medium=referral&utm_campaign=showcase) |
| 2026-10-20 | [Meshy Free to Houdini: Testing the Download and Cleanup Path](notes/meshy-3d-agent-houdini-cleanup.md) | [原文](https://digitalgarden.si/blog/meshy-3d-agent-houdini-cleanup/?utm_source=github&utm_medium=referral&utm_campaign=showcase) |
| 2026-10-19 | [How I Built a WebGPU 3D Garden with Houdini and Three.js](notes/webgpu-garden-houdini-threejs.md) | [原文](https://digitalgarden.si/blog/webgpu-garden-houdini-threejs/?utm_source=github&utm_medium=referral&utm_campaign=showcase) |
| 2026-10-19 | [Gaussian Splats in Three.js: Native Renderer and Spark Tested](notes/gaussian-splats-threejs.md) | [原文](https://digitalgarden.si/blog/gaussian-splats-threejs/?utm_source=github&utm_medium=referral&utm_campaign=showcase) |
| 2026-10-19 | [Houdini to Unreal with USD: A Tested Stage, HDA and Material Pipeline](notes/houdini-unreal-usd.md) | [原文](https://digitalgarden.si/blog/houdini-unreal-usd/?utm_source=github&utm_medium=referral&utm_campaign=showcase) |
| 2026-10-19 | [Procedural Plants for the Web: Houdini Geometry and Wind Data](notes/houdini-procedural-plants-realtime-web.md) | [原文](https://digitalgarden.si/blog/houdini-procedural-plants-realtime-web/?utm_source=github&utm_medium=referral&utm_campaign=showcase) |
| 2026-10-19 | [Houdini to Three.js: Testing glTF Compression and Instancing](notes/houdini-gltf-threejs-optimization.md) | [原文](https://digitalgarden.si/blog/houdini-gltf-threejs-optimization/?utm_source=github&utm_medium=referral&utm_campaign=showcase) |
| 2026-10-19 | [ComfyUI 3D Workflow: From a Million-Triangle Draft to a DCC-Tested Prop](notes/comfyui-3d-workflow.md) | [原文](https://digitalgarden.si/blog/comfyui-3d-workflow/?utm_source=github&utm_medium=referral&utm_campaign=showcase) |
| 2026-10-19 | [OpenUSD for Artists: A First Stage Tested in Houdini Solaris](notes/openusd-pipeline-beginners.md) | [原文](https://digitalgarden.si/blog/openusd-pipeline-beginners/?utm_source=github&utm_medium=referral&utm_campaign=showcase) |
| 2026-10-19 | [Houdini ML Volume Upres for Pyro: Pretrained Models and a Real Training Run](notes/houdini-ml-volume-upres-pyro.md) | [原文](https://digitalgarden.si/blog/houdini-ml-volume-upres-pyro/?utm_source=github&utm_medium=referral&utm_campaign=showcase) |
| 2026-10-18 | [I Tested machine-skill with Codex: Two Three.js Pump Simulations](notes/codex-machine-skill-threejs.md) | [原文](https://digitalgarden.si/blog/codex-machine-skill-threejs/?utm_source=github&utm_medium=referral&utm_campaign=showcase) |
| 2026-10-16 | [OpenUSD in Three.js: A Houdini Solaris Test of USD Web Viewer](notes/openusd-threejs-usd-web-viewer.md) | [原文](https://digitalgarden.si/blog/openusd-threejs-usd-web-viewer/?utm_source=github&utm_medium=referral&utm_campaign=showcase) |
| 2026-10-14 | [Google Gemini 4 Argon for Three.js: What Community Tests Actually Show](notes/gemini-4-argon-threejs.md) | [原文](https://digitalgarden.si/blog/gemini-4-argon-threejs/?utm_source=github&utm_medium=referral&utm_campaign=showcase) |
| 2026-10-14 | [Claude Code for 3D Artists: A Real Houdini Pipeline Setup](notes/claude-code-for-3d.md) | [原文](https://digitalgarden.si/blog/claude-code-for-3d/?utm_source=github&utm_medium=referral&utm_campaign=showcase) |

## 最新实测 · 2026-10-21

- [植物实例化基准：1k、10k、100k](https://digitalgarden.si/benchmarks/threejs-webgpu-vs-webgl-instancing/?utm_source=github&utm_medium=referral&utm_campaign=showcase)：每组五次的桌面测试，提供 CSV/JSON、明确失败记录和复现包。测量数据与图表采用 CC BY 4.0；没有声称已完成手机真机测试。
- [免费 PINOC SPZ 接入 Three.js](https://digitalgarden.si/blog/viggle-jst2-spz-threejs-garden/?utm_source=github&utm_medium=referral&utm_campaign=showcase)：同一生成花园实测原生 WebGPU、原生 WebGL2 fallback 与 Spark，包含加载、遮挡检查及 Spark/WebGPURenderer 的实际初始化失败。

[机器可读的基准汇总](https://digitalgarden.si/benchmarks/data/threejs-instancing-v1-summary.json)。以上正文为英文，旧实验与原有记录保留。

## 管线实测笔记 · 2026-10-20

五篇新实测附原始测量、可复现下载包及失败与兼容性边界。文章正文为英文；结果只适用于本次工作站和指定任务，不作通用工具排名。

- [Three.js WebGPU 与 WebGL：1,000 株植物](https://digitalgarden.si/blog/threejs-webgpu-vs-webgl-instanced-plants/?utm_source=github&utm_medium=referral&utm_campaign=showcase)
- [Houdini USD 与 glTF：浏览器功能检查](https://digitalgarden.si/blog/houdini-usd-vs-gltf-threejs/?utm_source=github&utm_medium=referral&utm_campaign=showcase)
- [Claude Code 与 Codex：同一道 Three.js 任务](https://digitalgarden.si/blog/claude-code-vs-codex-threejs/?utm_source=github&utm_medium=referral&utm_campaign=showcase)
- [Meshy 免费版到 Houdini：真实下载与清理](https://digitalgarden.si/blog/meshy-3d-agent-houdini-cleanup/?utm_source=github&utm_medium=referral&utm_campaign=showcase)
- [Spark、GaussianSplats3D 与 Three.js 原生加载](https://digitalgarden.si/blog/spark-vs-gaussiansplats3d-threejs/?utm_source=github&utm_medium=referral&utm_campaign=showcase)

[测量与复现包](https://digitalgarden.si/marketing/research/comparisons-20261020/results-2026-10-20.json)

## AI 助手的 MCP 笔记入口

公开只读 MCP 服务使用 Streamable HTTP，无需鉴权：`https://mcp.digitalgarden.si/mcp`。提供 `search_articles`、`get_article`、`list_topics`、`list_recent_articles`，可检索和阅读 Houdini、Three.js/WebGPU、glTF、OpenUSD 与 AI 工作流的中英文笔记，并返回原文规范链接。

[连接指南与示例](https://digitalgarden.si/zh/agents/?utm_source=github&utm_medium=referral&utm_campaign=showcase) · [技术博客](https://digitalgarden.si/blog/?utm_source=github&utm_medium=referral&utm_campaign=showcase)

本仓库仅保存展示说明，托管 MCP 是远程服务，此处不含可本地安装的服务端包。

## 分享与使用

个人参观免费。分享自己的拍摄作品时，请署名 **Digital Garden by Alicia** 并附 [digitalgarden.si](https://digitalgarden.si/)。包含冬季雪声音频的短片还需保留额外署名，详见[使用说明](https://digitalgarden.si/zh/terms/)与[素材许可](https://digitalgarden.si/zh/credits/)。

[网站商业授权](https://digitalgarden.si/zh/licensing/?utm_source=github&utm_medium=referral&utm_campaign=showcase)和[品牌花园定制](https://digitalgarden.si/zh/custom-gardens/?utm_source=github&utm_medium=referral&utm_campaign=showcase)采用询价与书面约定。

此仓库用于展示作品及官网入口，不分发花园运行源码、植物原始工程，也不为这些素材提供开源许可。[权利与来源说明](RIGHTS.md)
