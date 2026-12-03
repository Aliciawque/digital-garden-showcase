# What Eight Houdini COPs Runs Taught Me About Tileable Bark

[Original on Digital Garden](https://digitalgarden.si/blog/houdini-copernicus-nca-bark/)

I trained Houdini 22’s neural cellular automata on one bark texture. All eight short native TOP runs produced paired ONNX models and 512-square tiles in COPs. The first useful check was the actual input file. In my setup, the trainer received a darker converted JPEG from the PNG. Supplying an encoded JPEG from the same crop preserved its average RGB.

A lower loss also hid a failure. WIRE logged a lower loss than SIREN on the same medium crop, but produced a flat 8-bit image at 480 inference steps. The JPEG warm start had the clearest grooves. At 160 inference steps, its horizontal and vertical wrap ratios were **1.07 / 1.11**, compared with **2.52 / 2.36** for the source crop.

![The source bark and native COPs output repeated in two-by-two grids](https://digitalgarden.si/marketing/research/copernicus-nca-bark/bark-nca-tiling.png)

This was one texture and one seed. Codex assisted with the harness, evidence checks and writing. [Read the original study and get the reproducible files](https://digitalgarden.si/blog/houdini-copernicus-nca-bark/).
