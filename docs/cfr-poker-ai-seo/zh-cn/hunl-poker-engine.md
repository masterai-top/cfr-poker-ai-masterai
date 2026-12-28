# 德州扑克源码的组成：游戏引擎、求解器和训练层

德州扑克源码这一名称覆盖的范围很广。有些项目提供客户端与多人服务器，有些只实现牌型和规则，还有一些是博弈论研究代码。MasterAI CFR Poker AI 属于第三种，同时包含规则模型和若干训练、模拟组件。阅读源码时，不妨先把它拆成三个问题：游戏怎么走、结果怎么评价、策略怎么学习。

## 第一层：德州规则与状态树

规则模块应能区分翻牌前、翻牌、转牌和河牌，处理行动方、当前下注和终局。游戏树是这些状态及其转移的表达。对求解器而言，最危险的不是缺少某个高级参数，而是规则层允许了本不合法的动作、重复使用牌或错误结算筹码。

重点位置：[game/texas_holdem/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/game/texas_holdem)、[game/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/game)。

## 第二层：策略求解及统计

规则层告诉程序有哪些可能状态，求解器研究这些状态里的行为分布。公开源码中 [game/subgame_solving.py](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/game) 包含子博弈求解接口和参数对象。求解问题与游戏界面没有依赖关系，可以在不接入任何外部牌局的情况下进行本地研究。

评估时需要区分平均策略、当前策略、到达概率及期望收益；这些量即使都采用浮点数组表示，含义也不同。

## 第三层：训练与模拟

反事实价值学习、自博弈和监督策略网络属于学习层；原生蒙特卡洛组件属于模拟及计算工具。可从 [cfv/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/cfv)、[rela/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/rela)、[csrc/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/csrc) 和 [supervised_strategy/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/supervised_strategy) 核对。

## 不应混为一谈的能力

| 需求 | 本项目的公开定位 |
|---|---|
| HUNL 规则与策略研究 | 有对应研究模块 |
| CFR、价值网络、自博弈 | 有对应算法与学习模块 |
| 大厅、俱乐部、联盟、运营后台 | 不属于已证实的项目范围 |
| 多人赛事、资金结算 | 需独立的规则和系统设计 |
| 模型效果或完整安装包 | 需要实测与交付清单确认 |

如果需要对源码做二次研究，建议在规则层、算法层之间保持清晰接口。修改状态编码时同步检查测试、价值输入与训练样本，不要只改呈现层。

下一篇：[德州 AI 模块架构](cfr-poker-ai-architecture.md)；安装前先阅读[环境检查](poker-ai-reproducibility.md)。

## 从规则到服务的边界

本仓库公开目录不仅有扑克规则和求解组件，还包含 ipc、proto、redis、roomlogic 等工程模块。目录名称只能提示代码位置；是否组成完整可运行服务，仍要沿入口、配置和依赖实际核对。研究用引擎、训练系统和面向用户的运营平台是不同的验收对象。
