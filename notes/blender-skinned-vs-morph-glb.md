# The missing 17 pixels between two GLB keys

Two exports of a rotating leaf agreed at frames 16 and 20. At frame 18 the orange mark ended at column 439 with one joint and 422 with linear morph weights. Averaging the tip positions cuts across the arc. Adding a key at that instant hid the gap there, but the minimum radius across 181 frames still fell to 1.968016 instead of 2.

[English measurements and reproducible lab](https://digitalgarden.si/blog/blender-skinned-vs-morph-glb/)

## 叶尖在关键帧之间短了 17 像素

同一片叶子在第 16 和 20 帧都能对齐。到了第 18 帧，骨骼版的叶尖到达第 439 列，形态键版只到第 422 列。两点连成的弦切过圆弧，线性混合让叶片看起来变短了。加密到 91 个采样点后，这一帧重新对齐，但逐帧检查仍测到最短半径为 1.968016。

[中文实测与复现包](https://digitalgarden.si/zh/blog/blender-skinned-vs-morph-glb/)

Codex generated this summary from the local Blender and Three.js experiment. 本文摘要由 Codex 根据本机实测生成。
