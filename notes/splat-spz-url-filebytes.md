# The stopwatch that made fileBytes look faster

A 36 MB SPZ took 616.4 ms to initialize from bytes in Spark 2.5. That looked quicker than handing the loader a URL at 639.7 ms.

Then I moved the timer ahead of fetch. The bytes path took 695.0 ms end to end and its median renderer peak rose by 52.20 MiB over URL loading. All 20 fixed views matched across Spark 2.4 and 2.5. This was local HTTP, with the clock stopped before drawing.

[Measurements and scripts](https://digitalgarden.si/blog/splat-spz-url-filebytes/)

Codex assisted with testing and generated this summary from local measurements.

## 加载 SPZ，秒表晚按了一步就选错了方案

Spark 2.5 读内存里的字节用了 616.4 毫秒，直接传网址要 639.7 毫秒。问题在于，前一个数字漏掉了下载。

把计时起点挪到请求之前，先下载再传字节的总耗时中位数变成 695.0 毫秒，渲染进程峰值中位数比传网址高 52.20 MiB。两版 Spark 共 20 次固定机位截图逐像素一致。测试走本机回环，计时到初始化完成。

[中文实测与脚本](https://digitalgarden.si/zh/blog/splat-spz-url-filebytes/)

Codex 协助测试并根据本机数据生成摘要。
