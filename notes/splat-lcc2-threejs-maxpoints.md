# Why a zero splat budget still drew a church

I expected an empty canvas when I set maxPoints to zero. The XGrids mountain scan drew 379,409 splats instead. Its Three.js loader picks the coarsest complete level when none fit.

At a five-million budget, the scan loaded 3,451,199 splats. A separate T-Rex took the scene to 5,041,107. I would delay loadAsync for an empty start and show the selected count next to the budget.

[Four budgets, two local runs and the lab](https://digitalgarden.si/blog/splat-lcc2-threejs-maxpoints/)

## 点数预算设为零，山坡上怎么还有座教堂？

把 maxPoints 设为 0，XGrids 山景里仍有 379,409 个泼溅点。没有任何一档符合预算时，这个 Three.js 加载器会选最粗的一档。

五百万预算实际选中 3,451,199 点。再加一只独立的霸王龙，总数就到 5,041,107。想延迟加载，应该把 loadAsync 留到点击之后。

[四档点数、两轮耗时与复现包](https://digitalgarden.si/zh/blog/splat-lcc2-threejs-maxpoints/)

Codex generated this summary from local measurements. 本摘要由 Codex 根据本机实测生成。
