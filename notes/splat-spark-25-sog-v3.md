# A correct splat count hid 22,483 pixel errors

Spark 2.4.0 and 2.5.0 both reported 1,679,908 splats. On the older viewer the T-Rex looked fuzzy along its jaw and spine.

I compared the SOG v3 render with the original PLY at 960 × 540. Counting pixels where any RGB channel differed by more than 16 gave 22,483 in Spark 2.4 and 11 in 2.5 for the same near view.

To isolate compression, I decoded v3 back to PLY and rendered both paths. On 2.5 the mean absolute error stayed at or below 0.0011 across three views. I would keep a v2 export for viewers still on 2.4.

[See the frames, timing data and sorting video](https://digitalgarden.si/blog/splat-spark-25-sog-v3/)

Codex helped run the tests and generated this summary from the local measurements.

## 点数一个没少，霸王龙背上为什么多了一圈毛？

同一个 SOG v3，Spark 2.4 和 2.5 都读出了 1,679,908 个点。仔细看下颌和背脊，旧版的轮廓却变毛了。

在 960 × 540 的同一近景里，我对照原始 PLY，把任一 RGB 通道相差超过 16 的像素标出来。旧版有 22,483 个，新版只剩 11 个。

压缩本身也会产生误差。把同一份 v3 解回 PLY 再比较，两条路径在 2.5 的三个机位上平均绝对误差都不超过 0.0011。如果还要兼容 2.4，我会保留 v2 备份。

[看中文实测、误差图和排序视频](https://digitalgarden.si/zh/blog/splat-spark-25-sog-v3/)

Codex 协助本机测试，并根据实测数据生成这份摘要。
