# Houdini COPs 树皮纹理实测：先查训练输入，再看平铺接缝

[数字花园原文](https://digitalgarden.si/zh/blog/houdini-copernicus-nca-bark/)

我用同一份树皮素材在 Houdini 22 跑了八组 NCA 短训。原生 TOP 都导出了成对 ONNX，并在 COPs 里写出 512 方图。第一处差异出现在训练前：同一裁切的 PNG 被 TOP 转成了更暗的 JPEG，直接提供编码好的 JPEG 后，训练器读到的平均 RGB 接近源图。

低损失也可能掩盖输出问题。同一个中景输入下，WIRE 的记录损失低于 SIREN，但推理 480 步输出了 8 位纯色。JPEG 加配对检查点的纹理最清楚，160 步时横向和纵向接缝比分别为 **1.07 / 1.11**，源图为 **2.52 / 2.36**。

![树皮源图和原生 COPs 输出分别做 2×2 平铺](https://digitalgarden.si/marketing/research/copernicus-nca-bark/bark-nca-tiling.png)

本轮只测了同一个素材和随机种子。Codex 协助搭建测试、核对证据和撰写。[官网中文实测全文与复现包](https://digitalgarden.si/zh/blog/houdini-copernicus-nca-bark/)。
