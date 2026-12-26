# One pixel of motion on a 1.59M-splat T-Rex

A nine-frame pan exposed bright speckles when I disabled opacity compensation. On the same Houdini PLY, setting `antialiased: true, filterSize: 0.3` in Three.js r188 reduced the largest far-view channel error against r187 from 131 to 1 in both passes. The archive includes the frame viewer, seven configurations and GPU timing samples. Supply your own model.

[English test and offline viewer](https://digitalgarden.si/blog/splat-threejs-r188-antialiasing/)

## 横移一个像素，看清霸王龙远景的变化

同一只 1,589,908 点的霸王龙，拉远到五倍距离后，关闭补偿会让背部亮点更明显。显式开启抗锯齿并设 filterSize 为 0.3，两轮远景最大通道差都从默认的 131 降到 1。官网提供九帧对照、七组配置和 GPU 计时数据，模型需另备。

[中文实测与复现包](https://digitalgarden.si/zh/blog/splat-threejs-r188-antialiasing/)

Codex generated this summary from the local measurements. 本摘要由 Codex 根据本机实测生成。
