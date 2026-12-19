# Which SOG palette fits your upload cap?

A 500,000-splat race car exported at the 16,384 setting took 8,057,825 bytes. That misses an 8 MB cap by 57,825 bytes but leaves 330,783 bytes under an 8 MiB cap. At 8 MB, the best fit among the four exports was the 4,096 setting. Moving up one step reduced mean RGB error from 5.717 to 5.232 on three matching training views in Blender.

To check the results, read the actual palette count from shN.count and sort the source points into Morton order before comparing coefficients.

[English exercise, difference images and measurement scripts](https://digitalgarden.si/blog/blender-sog-palette/)

## 上传上限是 8 MB，SOG 调色板怎么选？

同一辆 50 万点赛车，16,384 档导出后是 8,057,825 字节。按十进制 8 MB 算超出 57,825 字节，按 8 MiB 算还剩 330,783 字节。前一种预算选 4,096 档，后一种可以选 16,384 档。三个训练机位的平均 RGB 误差从 5.717 降到 5.232。

[中文练习、对照图和复现脚本](https://digitalgarden.si/zh/blog/blender-sog-palette/)

Codex ran the local tests and prepared the summaries under Alicia’s direction.
