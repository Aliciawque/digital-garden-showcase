# What a still frame hides on a splatted T-Rex

The bright flecks on the dinosaur’s back looked like texture until I moved the view by one pixel. I split that move into eight steps, then checked how closely each intermediate frame followed a straight blend between the endpoints.

On the 854 × 480 canvas, the mean RGB deviation fell from 0.3981 to 0.2636 when I set filterSize to 0.3 with antialiasing enabled. Switching antialiasing off raised it to 1.2654. Reversing the test order gave the same ranking.

I’d check the toes before choosing the smoother setting. A low deviation can also mean you’ve softened a detail you wanted to keep.

[See the nine-frame test, GPU timings and scripts](https://digitalgarden.si/blog/splat-r188-480p-filter/)

Codex assisted with testing and generated this summary from the measurements.
