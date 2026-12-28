# 德州 GTO 研究：如何理解 EV、最佳响应和可利用度

项目介绍里经常出现 GTO（Game Theory Optimal）。在技术讨论中，必须先明确它指哪个游戏模型、哪个策略以及如何评价。对抽象后的双人零和博弈研究均衡策略，并不等于证明同一策略在任意真实玩法、不同筹码条件或多人桌中都有最优表现。

## 期望收益不是均衡证明

EV（Expected Value）是按条件及概率加权后的期望收益。两套策略进行离线比较，可能得到各自的期望收益，但该结果依赖参与比较的策略及样本条件。某套策略在一组测试中取得更高 EV，不足以证明其与纳什均衡之间的距离更小。

最佳响应则是一个不同问题：给定对手策略，在规定的信息结构和可行动作中寻找能够获得较高收益的响应。

## 可利用度需要先统一口径

在两人零和博弈中，研究者常用最佳响应收益衡量策略的偏离程度。具体实现可能报告双方偏差之和、平均值或按大盲归一化的量。未确认定义前，不能将两个仓库显示的数字直接放在一起比较。

例如：

| 输出或指标 | 核对重点 |
|---|---|
| EV | 玩家视角、筹码单位与样本条件 |
| Best response value | 对手策略、动作抽象及信息限制 |
| Exploitability | 求和还是平均，单位与模型边界 |
| 训练损失 | 对应的目标、数据集和归一化 |

MasterAI CFR Poker AI 的公开项目说明列有 EV、最佳响应与可利用度相关研究工具。阅读 [game/subgame_solving.py](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/game) 和 [tests/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/tests) 时，建议先核对这些定义，再查看输出。

## 如何保存一份可审阅的结果

实验记录应包含 Git commit、规则及动作范围、随机种子或随机性说明、样本范围、指标定义及运行条件。模型文件和配置需要有对应关系。

这里不提供未经复现的胜率、收益率或“达到绝对 GTO”的结论。更有意义的是明确某个结果是否可以在相同离线条件下复查。

延伸阅读：[CFR 的平均策略](cfr-poker-algorithm.md) · [蒙特卡洛与采样误差](poker-monte-carlo-evaluation.md) · [构建和验证](poker-ai-reproducibility.md)

## 结合本项目的基准报告

仓库现有 [BENCHMARKS.md](https://github.com/masterai-top/cfr-poker-ai-masterai/blob/main/BENCHMARKS.md) 要求记录 commit、对手版本、规则、盲注、筹码深度、手数、座位轮换、指标和不确定性。README 曾报告的胜率应明确标注为项目历史报告值；没有完整原始日志与方法时，不宜改写成已独立验证的性能承诺。
