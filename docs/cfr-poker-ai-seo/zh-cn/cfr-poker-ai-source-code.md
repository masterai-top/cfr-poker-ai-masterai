# 德州 AI 源码怎么选：公开代码、模型与可复现实验

下载一份 Poker AI Source Code 后，最容易出现的误解是把“源码可见”和“训练环境完整”当成一回事。研究型仓库通常包括算法实现、实验脚本及部分辅助模块，但模型权重、原生扩展依赖、历史数据和运行环境需要单独核对。判断一份德州 AI 源码，首先应该看项目能否解释清楚计算的边界。

## MasterAI CFR Poker AI 的阅读入口

代码以 Python 研究模块为主，并有 C++ 计算相关组件。公开项目说明列出了 HUNL 游戏建模、CFR 子博弈、递归求解、价值学习、自博弈、监督策略及蒙特卡洛工具。下面几个目录适合用于源码审阅：

- [game/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/game)：先区分游戏状态与求解过程。
- [conf/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/conf)：检查实验参数从何处加载。
- [csrc/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/csrc)：核对原生代码及其绑定边界。
- [supervised_strategy/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/supervised_strategy)：研究策略标签和监督学习组件。
- [cfv/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/cfv)：了解反事实价值学习。

如果目标是阅读 CFR 实现，通常没有必要从全部训练服务开始部署；先看相应的算法文件和测试，有助于减少环境问题。

## 下载之前需要确认的五个问题

| 检查项 | 需要的证据 |
|---|---|
| 代码范围 | 文件列表、入口及实际调用关系 |
| 运行依赖 | 可复查的依赖版本、编译配置 |
| 模型与数据 | 文件是否实际提供、格式及使用许可 |
| 结果验证 | 固定配置、版本、测试日志和指标定义 |
| 使用权限 | 当前许可证及第三方依赖条款 |

仓库的 [License.md](https://github.com/masterai-top/cfr-poker-ai-masterai/blob/main/License.md) 可供核对。公开页面列有 MIT 许可证文字及额外的商用授权联系信息；涉及其他交付物、模型权重、定制服务或第三方资产时，应分别确认范围，不要仅根据 README 标题推定交付内容。

## 常见问题

**是否有一键运行程序？** 公开仓库介绍提到了历史组件及环境配置，并未证明具备完整的一键安装包。应以实际提交版本和构建结果为准。

**能否作为完整德州游戏平台？** 研究求解代码与大厅、账号、房间、客户端等运营功能是不同层次。本仓库面向离线研究；如需游戏系统，应另外核对功能清单。

**可否直接评价模型好坏？** 没有相同的游戏模型、对局条件及评估方法，不宜下结论。先进行可重复的离线测试，再讨论指标。

相关文档：[源码目录与能力范围](hunl-poker-engine.md) · [本地环境检查](poker-ai-reproducibility.md) · [GTO 评估口径](poker-ai-benchmarking.md)

## 本仓库的源码与授权核对

项目同时包含 csrc、game、cfv、rela、supervised_strategy、benchmark 以及 IPC、Protobuf、Redis 和房间逻辑等目录。源码可见不等于所有运行依赖、模型或服务配置均已打包；请按实际交付清单逐项核实。

根目录的 [LICENSE](https://github.com/masterai-top/cfr-poker-ai-masterai/blob/main/LICENSE) 与 [License.md](https://github.com/masterai-top/cfr-poker-ai-masterai/blob/main/License.md) 存在许可文本不一致的风险。准备修改、分发或商用前，应由维护者澄清适用许可及第三方依赖条件。README 中的历史基准结果也须结合 [BENCHMARKS.md](https://github.com/masterai-top/cfr-poker-ai-masterai/blob/main/BENCHMARKS.md) 解释。
