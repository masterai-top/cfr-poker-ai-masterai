# ReBeL 风格德州扑克 AI：公共状态、信念与价值估计

在不完全信息博弈里，同一张公共牌面不能唯一确定局面。两次到达同一牌面时，前面的动作历史可能完全不同，未公开的手牌分布也会因此改变。如果把所有未观察到的牌一律视为等概率，就丢失了历史携带的信息。

ReBeL（Recursive Belief-based Learning）把信念状态、局部搜索和学习联系起来。MasterAI CFR Poker AI 的项目说明将自己的相关模块称为 ReBeL 风格递归求解；这是一种技术路线描述，并不表示它与原始论文的实现、训练规模或基准结果完全一致。

## 公共信息与私有信息

公共状态记录各参与者共同观察到的信息，例如公共牌和动作历史。私有信息则包括各自可见的底牌。在公共状态之上研究双方对可能手牌的信念，可以使后续子问题与前面的历史保持联系。

树被截断时，叶节点不一定已经进入终局。此时，价值网络所估计的量不是简单的摊牌胜率，而是与当前博弈及信念条件相关的续局价值。叶值预测有误差，误差会传递到子问题的求解结果中。

## 公开源码相关位置

- [game/recursive_solving.py](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/game)：递归求解逻辑。
- [robot/rebel/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/robot)：项目所列的 ReBeL 风格研究接口。
- [cfv/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/cfv)：反事实价值学习模块。
- [conf/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/conf)：实验配置及相关路径。

适宜先检查公共状态和信念输入的表示，再阅读网络调用。需要核对的不仅是张量形状，也包括手牌索引、玩家顺序及价值尺度；它们在接口两端必须语义一致。

## 实验记录中要交代的限制

如果实验采用截断搜索，报告中应区分真实终局价值与模型估计叶值。如果更换网络或动作抽象，应保留原实验配置，以免新的结果无法复查。

这部分内容面向离线算法研究，不涉及外部牌桌接入或实时决策。原始理论可参阅 Brown 等人的 *Combining Deep Reinforcement Learning and Search for Imperfect-Information Games*（NeurIPS 2020）。

相关：[CFR](cfr-poker-algorithm.md) · [价值网络与强化学习](poker-ai-reinforcement-learning.md) · [自博弈数据](poker-ai-self-play.md)

## 研究路线与实现声明

项目 README 描述公共状态建模、局部搜索和连续重解思路，并列出反事实价值与策略训练模块。这些描述说明研究方向，不等于对某一论文实现的逐项复刻声明。应沿 game、cfv、robot 与训练入口追踪真实数据流，并记录模型、配置和搜索边界。
