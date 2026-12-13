### 在单卡 3090 上把 AI 视频生成跑明白

Benchmarking AI video generation on one 24 GB GPU. 数字在前，形容词在后。

| 在做的事 | 是什么 |
|---|---|
| **[h3-3090-bench](https://github.com/yanbangqing-beep/h3-3090-bench)** | MiniMax H3 在单卡 RTX 3090 上的耗时与显存峰值：27 次运行，冷/热缓存分开报，失败案例和缓存陷阱一起写。跨卡的 [HARDWARE.md](https://github.com/yanbangqing-beep/h3-3090-bench/blob/master/HARDWARE.md) 一行一卡一用例，每个 run id 都链到 `results.jsonl` 的具体行，CI 检查链接有没有指错行 |
| **[astra-lab](https://github.com/yanbangqing-beep/astra-lab)** | GPT-6.3 Astra 的中文优先索引：29 条（18 个案例 + 7 个给模型做的工具与基建 + 4 条研究）、5 个简报模板，每条带来源；被收录的作者会收到一条校对 issue，可以要求改措辞或下架 |
| **[nexor](https://github.com/yanbangqing-beep/nexor)** | 本地优先的 TUI agent 编排器，给 Claude Code、Codex 这类 CLI 用 |
| **DSH 插件** | 家里 3090 远控、云盘交付、识图、生图——把每天要用的几件小事挂到手边 |

做法三句：同一个种子、同一台机器，冷热缓存分开报；每个结论后面挂着能复现的标签；说不准的地方写"不知道"。

结论先看这两个：单卡跑视频的 [实测数据](https://github.com/yanbangqing-beep/h3-3090-bench#at-a-glance) · 用 Astra 做东西的 [项目与简报](https://github.com/yanbangqing-beep/astra-lab)

<sub>数字都有落点：h3 的每行链到 <code>results.jsonl</code> 的具体行，astra 的每条链到来源；发现错的欢迎在 issue 里指。</sub>
