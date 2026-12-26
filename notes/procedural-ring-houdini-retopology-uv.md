# A closed ring can hide 904 reversed UV triangles

At three camera angles, switching between FrontSide and DoubleSide changed zero mask pixels. Checking the signed area of each UV triangle told a different story. Houdini Remesh reversed 904 of 3,370 triangles relative to the input. Enabling UV Seams removed the reversals but left 16 zero-area UV triangles.

[English measurements and reproducible lab](https://digitalgarden.si/blog/procedural-ring-houdini-retopology-uv/)

## 闭合圆环里藏着 904 个 UV 反向三角形

换了三个机位，单双面渲染的遮罩都完全一致。逐面计算 UV 有向面积却发现，Houdini Remesh 输出的 3,370 个三角形里有 904 个相对输入反向。开启 UV Seams 后，反向计数归零，仍有 16 个三角形的 UV 面积为零。

[中文实测与复现包](https://digitalgarden.si/zh/blog/procedural-ring-houdini-retopology-uv/)

Codex generated this summary from the local Houdini and Three.js experiment. 本摘要由 Codex 根据本机实测生成。
