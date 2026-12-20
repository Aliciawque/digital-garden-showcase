# A moving T-Rex with a frozen shadow

The tail moved in the color pass. The ground stayed unchanged even when the depth pass ran 180 times in 180 frames. Redrawing the original 6,000 splats kept reproducing the rest pose.

On this two-bone rig, the depth shader needed the same skinning transform as the visible pass. The cache also had to track the bone texture version. With both changes, +30° changed 1,833 ground pixels and −30° changed 2,237. Reversing the test order gave the same counts. The dark silhouette still missed the projected tip.

[English exercise, comparison and measurements](https://digitalgarden.si/blog/houdini-trex-tail-shadow/)

## 尾巴动了，影子为什么不动？

在 6,000 个高斯点里，我把 511 个点分给尾骨。只刷新缓存时，180 帧里深度图重画了 180 次，地面却没有一个像素达到变化阈值。投影着色器读到的仍是静止姿势。

让投影路径也计算蒙皮，并在骨骼贴图版本变化时更新缓存后，尾巴摆到 +30° 和 −30°，地面分别变化了 1,833 和 2,237 个像素。把测试顺序颠倒，结果一样。影子跟着转了，轮廓仍没覆盖理论尾尖。

[中文练习、对照图和实测记录](https://digitalgarden.si/zh/blog/houdini-trex-tail-shadow/)

Codex ran the local tests and prepared the summaries under Alicia’s direction.
