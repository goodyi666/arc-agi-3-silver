# ARC-AGI-3 前两名方案对比

| 方案 | Kaggle 最终私榜 | 作者复盘中的公开榜成绩 |
| --- | --- | --- |
| **ARC3 V2 F1（我们）** | **第 192 / 4,923，银牌** | — |
| Tufa Labs · Seal | 第 1，72.56% | 70.2，第 2 |
| Yi-Chia Chen @ Fields Model · ARC-Code | 第 2，71.16% | 75.56，第 1 |

两篇复盘标题引用的榜单口径不同。Tufa Labs 的标题标注的是公开榜第 2，ARC-Code 的标题同时注明最终第 2 和公开榜第 1。私榜分数是比赛的动作效率分数，包含通关进度与相对于人类的动作效率。我们的公开记录以证书所列名次为准。 [官方最终结果](https://arcprize.org/blog/arc-prize-2026-results-analysis) · [Kaggle 银牌证书](https://www.kaggle.com/certification/competitions/iehaoyi/arc-prize-2026-arc-agi-3) · [Tufa Labs 复盘](https://www.kaggle.com/competitions/arc-prize-2026-arc-agi-3/writeups/general-approaches-now-beat-domain-specific-tricks) · [ARC-Code 复盘](https://www.kaggle.com/competitions/arc-prize-2026-arc-agi-3/writeups/arc-agi-3-2nd-place-solution)

## 差距在哪里

### 1. 从一步预测到多步规划

我们的 `expect` 将可检验的观测和实际动作绑在一起。发生意外时可以尽早停手，动画反馈还能避免把有意义的变化当作无效。这仍主要解决执行前后的校验。Seal 让模型写出可执行的状态转移，再搜索可能通向胜利或未知状态的路径。它同样设置了预测失配时的停手机制，并允许模型按需跳过世界模型工具。对于有可靠转移规则的游戏，我们可以在现有验证接口前加一个可选的本地规划步骤。模型不确定的地方可以先设计低成本探测动作。 [我们的 Notebook](../submission.ipynb) · [Tufa Labs 复盘](https://www.kaggle.com/competitions/arc-prize-2026-arc-agi-3/writeups/general-approaches-now-beat-domain-specific-tricks)

### 2. 从代码复用到可恢复的游戏理解

我们的工作区保留通过测试的 Python 模块，继承的 harness 也有历史摘要。冻结的观察和预测记录为核验提供了材料，但没有专门的跨关流程把它们整理成可检索的规则、反例和待验证假设。ARC-Code 将这些内容和脚本写入游戏工作区，并在上下文压缩后恢复；对长时间卡住的关卡，它还让只读 reviewer 检查状态。我们可以先让主智能体在过关或压缩前保存简短、带证据的规则记录。只读 reviewer 可以等到日志显示长时间停滞较普遍时再比较，论文中这一模块的净收益缺少独立证据。 [我们的 Notebook](../submission.ipynb) · [Chen 与 Frieder 技术报告 §5、§6](https://preprints.friederrrr.org/ARC_Prize_2026_Chen_Frieder.pdf#page=14)

### 3. 从限制活跃流到提高同预算内的产出

三套方案都用了 Qwen3.8-Flash-Next，但权重和服务端不同。我们沿用 AutoRound INT4、Pennyroyal 和现成 drafter，比赛配置允许多游戏排队，以 10 条活跃推理流作为调度上限。Seal 对专家剪枝和蒸馏、低精度 KV cache、专门训练的 drafter 和推理内核做了联合优化。ARC-Code 用低比特专家权重、NVFP4 KV cache、主机端稀疏注意力历史和会话缓存，在同一张 RTX PRO 6000 上支持 110 场游戏并行。这里的活跃流与并行游戏数口径不同。对我们的系统，应先量化 GPU 时间花在生成、重复 prefill、排队还是游戏执行上，再决定优化哪一段。 [我们的 Notebook](../submission.ipynb) · [Seal 实现](https://github.com/Tufalabs/arc-prize-2026) · [ARC-Code 实现](https://github.com/ycchen-tw/ARC-Forge-2026) · [Chen 与 Frieder 技术报告 §A](https://preprints.friederrrr.org/ARC_Prize_2026_Chen_Frieder.pdf#page=60)

这些比较给出的是可检验的差距假设。榜单每一行对应整套系统。Tufa Labs 在其开发环境中观察到强制使用世界模型会掉分，ARC-Code 的复跑也显示相同配置的分数有波动。应通过只改变一个组件的实验来判断它对我们是否有效。 [Tufa Labs 复盘](https://www.kaggle.com/competitions/arc-prize-2026-arc-agi-3/writeups/general-approaches-now-beat-domain-specific-tricks) · [Chen 与 Frieder 技术报告 §2](https://preprints.friederrrr.org/ARC_Prize_2026_Chen_Frieder.pdf#page=3)

## 下一步实验

1. **先试带证据的跨关记忆。** 以 F1 为对照，只增加一份按游戏存放的记录，保存已确认规则、反例和待验证假设，并引用对应的帧、动作或预测日志。重点看新关卡首段的重复探测是否减少，以及后续关卡的通关率和动作效率是否提高。
2. **再试可选的多步模拟。** 仅在已有经过观察验证的转移规则时让工具搜索候选路径，真实执行继续沿用 `expect` 对照环境反馈。分别记录模型提前放弃的无效路线，以及模拟错误导致的额外动作。
3. **用测量结果决定服务优化。** 从现有 F1 配置记录每局生成 token、prefill 时间、活跃流、排队时间和缓存利用率。先逐项测试能复用上下文的服务配置和并发上限，再评估换 drafter 或改 KV cache。目标是在同一总时限内让更多游戏完成有效探索。

在公开游戏上冻结游戏列表、权重、采样配置和每次总时限，对同一游戏做多次配对运行，报告按游戏汇总的 RHAE、通关层数、动作数和 token 开销。保留游戏级差值，避免用少数明显上涨的游戏代替全体结果。用同墙钟预算评估端到端收益，另加同 token 预算比较智能体行为。若需单独归因三项现有改动，可复用 Notebook 的 B0–B3 开关。这些实验是后续路线。
