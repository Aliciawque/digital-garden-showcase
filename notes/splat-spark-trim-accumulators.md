# The second T-Rex left. Why were the buffers still full?

I removed one of two meshes sharing a forest in Spark 2.5. Calling trimAccumulators() on the next line left 5,044,224 slots reserved.

After the smaller scene reached the display, the same call left 3,362,816 slots. Adding the mesh back restored the original pixels in all 15 trials. For quick toggles I would keep the capacity. These are buffer slots, not measured VRAM.

[Measurements and scripts](https://digitalgarden.si/blog/splat-spark-trim-accumulators/)

Codex assisted with testing and generated this summary from local measurements.
