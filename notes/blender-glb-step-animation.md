# To check a stop-motion export, look between the keys

I made two GLBs with identical binary data. Only the interpolation changed. At frames 0, 2 and 4 the seed was at the same height in both files.

Frame 1 gave it away. Blender held the original at 0.67 and placed the linear control at 1.08. A half-frame check confirmed the hold. The third key simply brings the seed back to its starting point.

[Download the files and check the nine samples](https://digitalgarden.si/blog/blender-glb-step-animation/)

Codex assisted with testing and generated this summary from the measurements.
