# When two point budgets load the same mountain in Three.js

Two positions on a slider can buy exactly the same view. In the XGRIDS mountain scan, budgets of 1,663,593 and 3,451,198 both loaded 1,663,592 splats. Both loads returned 20,358,622 bytes of model data.

One more point at the upper end changed the bill. At 3,451,199 the loader selected the next complete level and fetched 41,481,307 bytes. I got the same counts running the six budgets in reverse.

For a Three.js preview, I’d read the scan’s lodSplats array first. Show the selected level beside the slider and skip the request while that level stays the same.

[Check both thresholds and download the test scripts](https://digitalgarden.si/blog/splat-lcc2-budget-thresholds/)

Codex assisted with testing and generated this summary from the measurements.
