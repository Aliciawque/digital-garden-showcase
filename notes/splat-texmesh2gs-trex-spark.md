# 42,580 more splats filled gaps but barely changed the outer edge

I converted a textured T-Rex mesh into a Gaussian PLY with TexMesh2GS. At detail 1, Spark drew 26,731 splats. At detail 2 it drew 69,311. I expected a cleaner edge all the way around the dinosaur.

In the side view, missing pixels dropped from 445 to 112. Extra pixels went from 2171 to 2170. A single mismatch total would have hidden where the improvement came from.

I compared alpha masks at 128 out of 255 against the mesh at 960 × 540. The trained PLY was brighter, so I kept color out of this comparison. The two static views say nothing about flicker in motion.

[See both camera angles, GPU timings and scripts](https://digitalgarden.si/blog/splat-texmesh2gs-trex-spark/)

Codex generated this summary from local measurements.

## 霸王龙多了 42,580 个高斯点，外缘只少了一个像素

把带贴图的霸王龙网格交给 TexMesh2GS，细节从 1 调到 2，点数从 26,731 增加到 69,311。我原以为整圈边缘都会更贴合原网格。

侧面实测，漏掉的像素从 445 降到 112，轮廓外多出的像素却只从 2171 降到 2170。把两类误差分开看，才知道新增的点主要填在了哪里。

在 Spark 2.4 中用 960 × 540 画布逐像素比较，透明度阈值为 128/255。训练版更亮，这次只比较轮廓覆盖。两个静止机位无法说明运动中的闪烁情况。

[查看两个机位的对照图、GPU 数据和复现脚本](https://digitalgarden.si/zh/blog/splat-texmesh2gs-trex-spark/)

本摘要由 Codex 根据本机实测生成。
