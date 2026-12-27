# How a comet lost its tail in a 132-byte GLB

The comet had a tail on frame five in Blender. Each of my three GLB exports weighed just 132 bytes. The mesh count inside each file was zero.

I returned to frame five in Blender 5.3 with Smear Lab 1.1.0 and enabled Current Frame. Each export now had one mesh. Pinning the eye and badge cut the trail from 2000 triangles to 712.

The next clue was the first animation sample at 1/24 second. In Three.js r187 the actor met its trail at 5/24 seconds. Stepping through frames four, five and six added 0, 1 and 0 draw calls for the pinned trail.

[Frame comparisons, GLBs and reproduction scripts](https://digitalgarden.si/blog/blender-smear-lab-threejs-glb/)

Codex generated this summary from local tests.

## 小彗星的尾巴，为什么导出 GLB 后就消失了？

第 5 帧在 Blender 里看得见拖尾，导出的三个 GLB 却各只有 132 字节。打开文件看了一眼，网格数都是零。

用 Blender 5.3 和 Smear Lab 1.1.0 重新定位到第 5 帧，开启「当前帧」再导出，三份文件各有一个网格。固定眼睛和徽章后，拖尾从 2000 个三角形降到 712 个。

还有一帧偏差。这份动画的首个采样在 1/24 秒。Three.js r187 取到 5/24 秒，角色才和拖尾对齐。逐帧检查时，固定组版本在第 4、5、6 帧分别多出 0、1、0 次绘制调用。

[逐帧对照、GLB 和复现脚本](https://digitalgarden.si/zh/blog/blender-smear-lab-threejs-glb/)

本摘要由 Codex 根据本机实测生成。
