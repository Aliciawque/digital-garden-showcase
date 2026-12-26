# A shadow under a T-Rex left one question open

The dinosaur cast a shadow, but would an opaque mesh hide its legs? I toggled the dinosaur in the color pass and left the shadow alone. Without the block, 2,164 pixels in the crop changed by at least eight levels in one channel. Behind the block, all 7,200 pixels matched exactly.

Adding the dinosaur as a shadow caster in TypeGPU Kit increased the first camera's GPU median by 0.787 ms. Spark ran with a different shadow workload, so I kept that comparison separate.

[Three camera angles, timings and the depth test](https://digitalgarden.si/blog/splat-typegpu-kit-shadows/)

## 有影子就说明遮挡正确吗？我给霸王龙加了一块挡板

保留恐龙投影，只切换恐龙在颜色通道里的显隐。没有挡板时，腿部选区有 2,164 个像素的通道差达到 8 级。放回挡板，7,200 个像素完全一致。

在 TypeGPU Kit 第一机位，把恐龙加入投影后，GPU 耗时中位数增加 0.787 ms。Spark 这次没画同样的阴影，所以我把两者分开记录。

[三机位对照、计时数据和复现包](https://digitalgarden.si/zh/blog/splat-typegpu-kit-shadows/)

Codex generated this summary from local measurements. 本摘要由 Codex 根据本机实测生成。
