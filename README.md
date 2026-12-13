### 在单卡 3090 上把 AI 视频生成跑明白

Benchmarking AI video generation on one 24 GB GPU. 数字在前，形容词在后。

2026-12-13：h3-3090-bench 发了 [v1.0.0 复现工具包](https://github.com/yanbangqing-beep/h3-3090-bench/releases/latest)（4 个工作流 + 11 个脚本 + results.jsonl），仓库 README 现在有[中文入口](https://github.com/yanbangqing-beep/h3-3090-bench/blob/master/README.zh.md)。

| 在做的事 | 是什么 |
|---|---|
| **[h3-3090-bench](https://github.com/yanbangqing-beep/h3-3090-bench)** | MiniMax H3 在单卡 RTX 3090 上的耗时与显存峰值：冷/热缓存分开报，失败案例和缓存陷阱也一起写 |
| **[astra-lab](https://github.com/yanbangqing-beep/astra-lab)** | GPT-6.3 Astra 的创作索引：18 个可复现案例、5 个简报模板、工具链与额度实测，中文优先、英文也能读 |
| **[nexor](https://github.com/yanbangqing-beep/nexor)** | 本地优先的 TUI agent 编排器，给 Claude Code、Codex 这类 CLI 用 |
| **DSH 插件** | 家里 3090 远控、云盘交付、识图、生图——把每天要用的几件小事挂到手边 |

做法三句：同一个种子、同一台机器，冷热缓存分开报；每个结论后面挂着能复现的标签；说不准的地方写"不知道"。

---

想看结论先看这两个：单卡跑视频的 [实测数据](https://github.com/yanbangqing-beep/h3-3090-bench#at-a-glance) · 用 Astra 做东西的 [项目与简报](https://github.com/yanbangqing-beep/astra-lab)
