# Why two 500,000-splat files differed by 42 MB

Two exports of the same IndyCar scene reached 500,000 splats after 30,000 steps. The ColmapView PLY weighed 76 MB and the Brush PLY weighed 118 MB.

The difference fits in one line of arithmetic. Degree-three spherical harmonics store 21 more floats per point than degree two. Multiply 21 by four bytes and half a million points and you get 42 MB.

The smaller file scored higher on three training views in both Spark and Blender EEVEE. But at 7,000 steps the result for frame 485 flipped when I changed renderers. For a web delivery I would check the actual viewer before choosing a checkpoint. These static views cannot measure shimmer in motion.

[Read the full comparison and download the scripts](https://digitalgarden.si/blog/splat-colmapview-webgpu-brush/)

Codex helped run the local tests and generated this summary from the measurements.

## 同样 50 万个高斯点，为什么两个 PLY 相差 42 MB？

同一段赛车素材，训练三万步，两份文件都停在 50 万点。ColmapView 导出的 PLY 是 76 MB，Brush 的是 118 MB。

打开文件头就能算出差值。三阶球谐比二阶每点多存 21 个单精度数，每个占 4 字节。乘上 50 万点，正好是 42 MB。

三万步时，较小的文件在 Spark 和 Blender EEVEE 的三个训练机位上得分都更高。但七千步的第 485 帧，换个渲染器排名就反过来了。要交付网页，我会先在目标查看器里比较。静帧也无法判断运动时的闪烁。

[查看中文实测、对照图和复现脚本](https://digitalgarden.si/zh/blog/splat-colmapview-webgpu-brush/)

Codex 协助本机测试，并根据测量结果生成这份摘要。
