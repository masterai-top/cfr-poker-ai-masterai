# 德州 CFR 算法：反事实遗憾与平均策略

Counterfactual Regret Minimization（CFR，反事实遗憾最小化）是研究不完全信息博弈的经典方法。德州扑克中的私牌不可见，求解时不能把对手的实际私牌当成每个参与者都知道的输入。CFR 围绕信息集组织决策，而不是直接对某一条已知双方底牌的完整路径做最优化。

## 反事实遗憾为什么有用

在一个信息集里，可以比较某个动作的反事实价值与当前策略的价值。差值表示这次迭代对该动作的遗憾贡献。这里的“反事实”涉及对手与机会节点的到达权重，并不是简单统计某次行动赚了多少筹码。

迭代不断累积相应的遗憾信息并更新策略。在满足相关假设的两人零和有限博弈模型中，CFR 的平均策略具有重要的均衡收敛性质。有限迭代、动作抽象、截断树与近似叶价值都会影响实际误差。

## 源码里先看这些概念

[game/subgame_solving.py](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/game) 中可找到以下接口或类名：

| 标识符 | 阅读目的 |
|---|---|
| `ISubgameSolver` | 理解求解器抽象接口 |
| `SubgameSolvingParams` | 核对迭代、深度和更新相关配置 |
| `TreeStrategyStats` | 区分节点值、到达概率和统计 |
| `PartialTreeTraverser` | 理解树遍历与状态计算之间的关系 |

代码中的 `get_strategy`、`get_sampling_strategy` 和 `get_belief_propogation_strategy` 是不同接口。名称相近，不表示返回的策略在所有调用场景里都能互换。尤其要注意策略的归一化范围以及被遮蔽的非法动作。

## 阅读、调试时的三个检查

首先，以一个有限的小博弈测试策略概率是否合规；其次，检查终局价值和玩家视角是否一致；最后，在固定配置下记录多个迭代点的评估结果，而不是只观察某次迭代的输出。

遗憾是否为正、训练损失是否下降，与完整模型中的可利用度并非同一个指标。比较 CFR 变体时，应注明采用的更新规则、树规模、迭代预算和评估口径。

关于 CFR 的原始研究可参阅 Zinkevich 等人的论文 *Regret Minimization in Games with Incomplete Information*（NeurIPS 2007）。项目中的递归近似问题见 [ReBeL 风格求解](recursive-poker-solving.md)，评估说明见 [GTO 与可利用度](poker-ai-benchmarking.md)。

## 对照仓库实现时

README 指向 csrc 中的 C++ CFR、博弈树和底层计算，也列出 game 状态逻辑与遗憾值文件。先追踪状态编码、遍历和策略平均，再对照小型测试。仓库现有结果和算法性质不能只凭 CFR 名称推出；实验需要说明动作抽象、迭代预算与指标定义。
