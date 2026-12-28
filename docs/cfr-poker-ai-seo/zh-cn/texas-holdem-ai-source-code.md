# 德州扑克 AI：从牌局状态到离线策略研究

MasterAI CFR Poker AI 的研究对象是 Heads-Up No-Limit Texas Hold'em（HUNL），即双人无限注德州扑克。它与多人牌桌、锦标赛、线上游戏客户端不是同一个问题。两名参与者的私牌互不可见，即使公共牌、底池及已发生的动作完全相同，双方对局面的判断仍可能不同。这也是扑克 AI 和象棋 AI 在建模上的主要区别。

## 为什么先从单挑德州开始

单挑环境中，行动顺序、位置和收益归属相对清晰，适合把规则错误与求解误差分开检查。无限注仍然带来很大的动作空间；如果把每个允许的筹码金额都当作独立分支，树的规模会迅速变大。因此不少研究代码会采用动作抽象，用有限的加注档位描述可选动作，保留弃牌、过牌、跟注以及全押等基本行为。

动作抽象是计算上的取舍，不是规则本身。比较两个 solver 时，若加注集合或有效筹码不同，即使都叫 Texas Hold'em AI，也不能直接横向比较结果。

## 按什么顺序读源码

本项目的公开 README 将研究流程划分为几个层次：

| 源码入口 | 阅读时关注的内容 |
|---|---|
| [game/texas_holdem/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/game/texas_holdem) | 牌、动作合法性、轮次及终局 |
| [game/subgame_solving.py](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/game) | 信息集、遗憾更新及策略统计 |
| [game/recursive_solving.py](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/game) | 公共状态与子博弈之间的衔接 |
| [cfv/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/cfv) | 价值估计与训练数据 |
| [tests/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/tests) | 规则和算法的回归检查 |

理解游戏规则之后，再研究 CFR 或神经网络。牌面编码、合法动作、收益单位中只要有一项不一致，训练误差看起来下降，也可能是在拟合错误的游戏。

## 怎样判断一个研究项目是否值得继续读

第一看规则实现是否可检查，第二看实验是否能复现，第三看评估是否限定在同一模型和条件下。不要把训练配置截图、演示界面或单次样本收益当作算法验证报告。

本项目适用于本地模拟、教学和算法实验。要研究多人德州，应另行核对多人行动顺序、边池、效用定义及求解模型，不能直接把两人模型当作完整游戏服务端。

延伸阅读：[HUNL 游戏状态](hunl-poker-ai.md) · [CFR 算法](cfr-poker-algorithm.md) · [模块架构](cfr-poker-ai-architecture.md)

[返回源码仓库](https://github.com/masterai-top/cfr-poker-ai-masterai)

## 本仓库的模块线索

MasterAI 的 README 将研究范围落在 HUNL、CFR、自我博弈、反事实价值与离线评估。阅读时可从 [game/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/game)、[csrc/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/csrc)、[cfv/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/cfv) 与 [robot/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/robot) 开始；若要理解工程服务边界，再看 [ipc/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/ipc)、[proto/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/proto)、[redis/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/redis) 和 [roomlogic/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/roomlogic)。

项目 README 曾列出对不同对手的胜率快照。该数值是仓库报告，不代表本次独立复现；实验结果应按 [基准报告规范](https://github.com/masterai-top/cfr-poker-ai-masterai/blob/main/BENCHMARKS.md) 与 [复现清单](https://github.com/masterai-top/cfr-poker-ai-masterai/blob/main/REPRODUCIBILITY.md) 补足条件。
