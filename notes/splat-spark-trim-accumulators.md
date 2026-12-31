# The second T-Rex left. Why were the buffers still full?

I removed one of two meshes sharing a forest in Spark 2.5. Calling trimAccumulators() on the next line left 5,044,224 slots reserved.

After the smaller scene reached the display, the same call left 3,362,816 slots. Adding the mesh back restored the original pixels in all 15 trials. For quick toggles I would keep the capacity. These are buffer slots, not measured VRAM.

[Measurements and scripts](https://digitalgarden.si/blog/splat-spark-trim-accumulators/)

Codex assisted with testing and generated this summary from local measurements.

## 霸王龙移走了，缓冲区为什么还占着？

两只霸王龙共用一份森林数据。在 Spark 2.5 移除一只后，下一行就调用 trimAccumulators()，仍然留着 5,044,224 个槽位。

等画面更新再调用，槽位降到 3,362,816 个。15 次重新加回模型，像素都和原来一致。频繁切换时我会留着容量，避免反复扩容。这里统计的是槽位，不能据此推算实际归还的显存。

[中文实测与脚本](https://digitalgarden.si/zh/blog/splat-spark-trim-accumulators/)

Codex 协助测试并根据本机数据生成摘要。
