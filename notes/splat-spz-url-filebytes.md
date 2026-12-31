# The stopwatch that made fileBytes look faster

A 36 MB SPZ took 616.4 ms to initialize from bytes in Spark 2.5. That looked quicker than handing the loader a URL at 639.7 ms.

Then I moved the timer ahead of fetch. The bytes path took 695.0 ms end to end and its median renderer peak rose by 52.20 MiB over URL loading. All 20 fixed views matched across Spark 2.4 and 2.5. This was local HTTP, with the clock stopped before drawing.

[Measurements and scripts](https://digitalgarden.si/blog/splat-spz-url-filebytes/)

Codex assisted with testing and generated this summary from local measurements.
