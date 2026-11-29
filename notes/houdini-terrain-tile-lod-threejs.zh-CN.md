# Three.js 相邻地块用同一张高度场，为什么切换 LOD 还会裂开？

[查看官网中文实测全文、方法与完整表格](https://digitalgarden.si/zh/blog/houdini-terrain-tile-lod-threejs/) · [English original](https://digitalgarden.si/blog/houdini-terrain-tile-lod-threejs/)

![同一浏览器机位下，左图原始边露出洋红色裂缝，右图缝合后闭合](https://digitalgarden.si/marketing/research/terrain-tile-lod-20261128/seam-webgl.png)

两块地形都读取同一份 Houdini 高度场。细侧每 2 个世界单位取一个点，粗侧每 8 个取一个点，沿边插值后仍出现了最大 0.06059 个世界单位的高差。把细侧的共边索引重排到粗侧 32 条边段上后，采样点的高差降为 0。

在 RTX 5070 Ti 上用 Three.js r187 的 WebGL2 和 WebGPU 完成 36 轮桌面测试，共 6,480 个浏览器帧间隔，其中 216 个为标记节点。六组标记节点的中位数均为 16.7 ms，计时范围是预热后的两块地形。冷启动、上传和 GPU 执行时长属于另外的测试。

[复现包](https://digitalgarden.si/marketing/research/terrain-tile-lod-20261128/terrain-tile-lod-repro.zip) · [逐帧 CSV](https://digitalgarden.si/marketing/research/terrain-tile-lod-20261128/frame-samples.csv) · [边界 CSV](https://digitalgarden.si/marketing/research/terrain-tile-lod-20261128/edge-samples.csv)

作者 Alicia Lu，3D 技术家、TA、独立开发者。Codex 辅助脚本、数据核对及写作。
