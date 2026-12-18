# SkySplat on 16 GB: the memory spike after growth stopped

I ran the same 102 IndyCar frames through the Windows Brush executable from SkySplat 0.5.3 twice. The high ceiling let the model grow to 5,508,655 splats. After growth stopped, a whole-board sample reached 14,311 MiB and triggered my launcher’s guard. Brush reported no out-of-memory error.

With a 500,000-splat ceiling, all 30,000 steps finished in 452.16 seconds. The board peaked at 4,106 MiB in that run. Starting loads differed. On frame 1057 the two new renders scored just 0.01 dB apart, yet the blue floor reflections looked different.

[Read the English study with matched images, measurement logs and scripts](https://digitalgarden.si/blog/blender-skysplat-memory/).

Codex ran the local tests and prepared this summary under Alicia’s direction.
