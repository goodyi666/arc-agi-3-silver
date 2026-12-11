# ARC-AGI-3 · Kaggle 银牌方案

**ARC Prize 2026 · 银牌 · 第 192 名 / 4,923 支队伍（前 3.9%）**

<a href="docs/kaggle-silver-certificate.png"><img src="docs/kaggle-silver-certificate.png" alt="Kaggle ARC Prize 2026 ARC-AGI-3 银牌证书，4,923 支队伍中第 192 名" width="640"></a>

我们在 Duck/TAAF 的 Python 工具式智能体上加入了三项改动，让模型能识别动作的动画反馈、复用经真实观测验证的代码，并在动作预测失配时停下来重新规划。这里收录最终计分版本 ARC3 V2 F1 的 [Notebook](submission.ipynb)。[Kaggle 证书](https://www.kaggle.com/certification/competitions/iehaoyi/arc-prize-2026-arc-agi-3) · [比赛榜单](https://www.kaggle.com/competitions/arc-prize-2026-arc-agi-3/leaderboard)

Silver medal solution for ARC Prize 2026 (ARC-AGI-3), ranked 192nd of 4,923 teams. The submission extends the Duck/TAAF agent with animation-aware action handling, observation-backed Python helpers, and optional action predictions checked by the host.

## 我们的方案

ARC-AGI-3 给智能体的是游戏画面和可执行动作。智能体需要边玩边发现规则，以较少的动作通关。我们的模型是 Qwen3.8-Flash-Next，沿用 Intel AutoRound INT4 权重、Albucino 的 draft checkpoint 和 Pennyroyal SGLang 服务。Duck/TAAF 提供游戏接口和 Python 执行环境，V2 F1 的改动集中在模型与环境交互的三处。 [比赛说明](https://www.kaggle.com/competitions/arc-prize-2026-arc-agi-3)

| 改动 | 实现 |
| --- | --- |
| 动画感知的动作保护 | 同时比较最终网格和中间动画。最终画面复原但中间出现变化时，保留该反馈，避免仅凭最终帧把动作判成无效并提前中断批次。 |
| 带回归检查的 Python 工作区 | 智能体用 `save_module` 保存解析网格和规划用的函数，并附上从当前游戏观察导出的测试。更新时以冻结的真实观测复查现有测试，失败就保留旧模块。模块可跨关复用，按游戏隔离。 |
| 可选的动作预测与核验 | 智能体可通过 `action(..., expect=...)` 声明预期像素、网格或状态标志。执行前检查预测格式，执行后比较实际反馈。首个失配会停止余下的批量动作，下一轮工具调用可以重新规划。 |

例如，智能体可以试着验证向右移动后某个坐标的颜色。如果第一次移动后的观测和预期不符，第二次移动不会执行。

```python
action(
    ["RIGHT", "RIGHT"],
    expect=[
        {"cells": [[20, 25, 9]]},
        {"cells": [[20, 26, 9]]},
    ],
)
```

这里的坐标和颜色用于说明接口。实际预测由智能体根据当前关卡观察生成。Notebook 默认启用三项改动（`F1`），也保留 `B0` 对照和三个单项开关 `B1/B2/B3`。银牌是整套提交的结果，三项改动各自的收益需要配对评估。

## 在 Kaggle 运行

1. 导入 [submission.ipynb](submission.ipynb)，选择 **RTX PRO 6000**，关闭 Internet。
2. 挂载下表中的比赛、数据集和模型，保留 Notebook 所引用的版本和挂载路径。
3. SGLang 服务使用 **CPython 3.12**。如果镜像已有可用的 3.12，Notebook 会自动选用。否则将 [官方 CPython 3.12.12 Linux x86-64 运行时归档](https://github.com/astral-sh/python-build-standalone/releases/download/20251014/cpython-3.12.12%2B20251014-x86_64-unknown-linux-gnu-install_only_stripped.tar.gz) 原样改名为 `python312-runtime.tar.gz.bin`，作为额外的 Kaggle Dataset 挂载。Notebook 会在解包前核对 SHA-256。Notebook 内核可以继续使用 3.13。
4. 运行 **Save Version → Save & Run All**。默认 `PROFILE="smoke"` 为离线公开游戏的短程检查，可改成 `"full"` 获得更长的公开游戏预算。正式计分路径由 Kaggle 的 `KAGGLE_IS_COMPETITION_RERUN` 环境变量开启；离线运行生成的占位提交文件只用于符合 Notebook 输出格式。

| 类型 | Kaggle 输入 |
| --- | --- |
| Competition | [arc-prize-2026-arc-agi-3](https://www.kaggle.com/competitions/arc-prize-2026-arc-agi-3/data) |
| Dataset | [dfranzen/pennyroyal-v253](https://www.kaggle.com/datasets/dfranzen/pennyroyal-v253) |
| Dataset | [dfranzen/taaf-kaggle-source-bundle-copy](https://www.kaggle.com/datasets/dfranzen/taaf-kaggle-source-bundle-copy) V1 |
| Target model | [dfranzen/intel-qwen3.8-flash-next-w4a16-autoround](https://www.kaggle.com/models/dfranzen/intel-qwen3.8-flash-next-w4a16-autoround)，Transformers/default/1 |
| Draft model | [dfranzen/albucino-qwen3-8-flash-next-drafter](https://www.kaggle.com/models/dfranzen/albucino-qwen3-8-flash-next-drafter)，Transformers/default/1 |

发布副本保留了最终计分 Notebook 的全部 25 个单元及其源码，清除了保存的输出、执行计数和运行元数据。本次发布做了源码对照和 Notebook 格式检查，没有重新跑 Kaggle 计分。第三方代码来源、许可和依赖见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

## 与最终前两名的对比

| 方案 | 最终结果 | 可借鉴的设计 |
| --- | --- | --- |
| **ARC3 V2 F1（我们）** | **银牌 · 192 / 4,923** | 把动画观察、经验证的工具复用和逐步预测核验接入同一条执行链。 |
| Tufa Labs · Seal | 第 1 名 · Private 72.56% | 保持工具可选，用持久 REPL 和可搜索的世界模型支持更长程的规划，同时优化模型服务吞吐。 |
| Yi-Chia Chen @ Fields Model · ARC-Code | 第 2 名 · Private 71.16% | 将规则、反例和脚本保存在文件中，跨上下文压缩恢复，并给停滞的游戏提供只读复核。 |

我们的预测主要检查下一步动作，工作区主要保留通过测试的代码。优先值得测试的是让规则和反例也能跨关保存，并能追溯到原始观测。在同模型、同游戏和同预算下先验证能否少做重复探索，再评估可选的模拟规划和推理吞吐优化。 [详细对比和实验路线](docs/comparison.md) · [官方最终成绩](https://arcprize.org/blog/arc-prize-2026-results-analysis)
