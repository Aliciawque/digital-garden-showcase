# Can TypeGPU Kit and Three.js draw the same GLB on one GPU device?

[Full study and reproduction lab](https://digitalgarden.si/blog/typegpu-vs-threejs-webgpu/) · [中文原文](https://digitalgarden.si/zh/blog/typegpu-vs-threejs-webgpu/)

I wanted to find out how much of an existing garden asset could move between WebGPU renderers. Both TypeGPU Kit 0.1.0 and Three.js r187 loaded the same 53,561-triangle Houdini lavender GLB on an RTX 5070 Ti.

![TypeGPU Kit on the left and Three.js on the right rendering the same lavender patch](https://digitalgarden.si/marketing/research/typegpu-20261124/garden-side-by-side.png)

- The median cold first render call returned at **203.9 ms in Kit** and **176.4 ms in Three.js**. RAF medians were **16.7 ms** for both. This is a startup comparison on one desktop fixture.
- Kit merged the scene into four indexed draws, compared with ten in Three.js. Instancing the model four times kept those counts while raising the geometry to 214,244 triangles.
- The two canvases drew successfully on the same `GPUDevice`. With WebGPU hidden in the desktop browser, Three.js used WebGL2 for the base scene. The Kit path stopped.

The original study includes separate tests for shadow and bloom, skin and instance-extension loading, and a runnable reproduction kit. Codex assisted with the harness, analysis and writing.

[Read the full experiment and download the lab](https://digitalgarden.si/blog/typegpu-vs-threejs-webgpu/) · [中文原文](https://digitalgarden.si/zh/blog/typegpu-vs-threejs-webgpu/)
