# Point Deform can move a Gaussian splat without turning it

[Read the original Digital Garden study](https://digitalgarden.si/blog/houdini-animated-gaussian-splats-point-deform/)

![Elongated Gaussians on a bent capsule reveal how attribute masks affect orientation](https://digitalgarden.si/marketing/research/houdini-workbooks-20261202/houdini-animated-gaussian-splats-point-deform.png)

Three Point Deform settings put the same probe in the same place at frame 30. With an empty attribute mask, the elongated splats near the tip kept their original orientation. Including `orient` rotated their median long axis by 90 degrees. The capsule made that difference easy to see.

The dinosaur experiment used two distinct models. The skeletal animation used 1,589,908 Gaussians supplied by the course author. A separate 200-step local training run on the course’s reduced dinosaur mesh produced 6,000 Gaussians. The article shows the animation and training results separately and identifies the missing tissue-slide caches.

[SideFX hybrid 3DGS character course](https://www.sidefx.com/tutorials/hybrid-3dgs-character-pipelines/)
