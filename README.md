### 在单卡 3090 上把 AI 视频生成跑明白

Benchmarking AI video generation on one 24 GB GPU. 数字在前，形容词在后。

| 在做的事 | 是什么 |
|---|---|
| **[h3-3090-bench](https://github.com/yanbangqing-beep/h3-3090-bench)** | MiniMax H3 在单卡 RTX 3090 上的耗时与显存峰值：冷/热缓存分开报，失败案例和缓存陷阱也一起写 |
| **[nexor](https://github.com/yanbangqing-beep/nexor)** | 本地优先的 TUI agent 编排器，给 Claude Code、Codex 这类 CLI 用 |
| **DSH 插件** | 家里 3090 远控、云盘交付、识图、生图——把每天要用的几件小事挂到手边 |

做法三句：同一个种子、同一台机器，冷热缓存分开报；每个结论后面挂着能复现的标签；说不准的地方写"不知道"。
