# 德州强化学习研究：反事实价值网络与监督策略模型

Poker AI 中的神经网络可以承担不同任务。有的网络预测某个局面的价值，有的网络输出动作概率，有的用于拟合求解器产生的策略标签。不能因为都使用 PyTorch，就把它们视为同一种模型。

MasterAI CFR Poker AI 的公开模块包括反事实价值学习和监督策略学习，适合从输入语义、训练目标、验证指标三个方面检查。

## 价值网络和策略网络不是一回事

价值估计需要明确输出属于哪一位玩家、对应哪些手牌，以及价值是按什么单位表示的。如果输入包含公共状态及信念，网络学习的是该条件下的估计值，其输出未必能直接解释为一副手牌的胜率。

策略模型通常描述合法动作上的概率分布。若目标来自既有求解器，学习过程可以看作对教师策略的近似；拟合得好只能说明在相应数据分布和损失定义下误差较小，并不等同于已获得更强的均衡策略。

| 模型 | 首先核对的量 |
|---|---|
| 反事实价值模型 | 价值单位、玩家顺序、手牌索引 |
| 策略模型 | 动作编码、合法动作遮罩、概率归一化 |
| 样本生成器 | 标签来源、配置、模型版本 |
| 验证数据 | 是否和训练样本有重复或泄漏 |

## 阅读入口

[cfv/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/cfv) 是反事实价值学习相关目录；[supervised_strategy/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/supervised_strategy) 用于研究策略数据和监督模型；[rela/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/rela) 涉及回放和数据循环。配置由 [conf/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/conf) 中相关文件提供，具体运行参数应以当前提交为准。

## 验证误差怎么才有解释力

先检查训练集与验证集来源，再理解损失函数。即便两个实验都报告较小的 loss，如果价值归一化尺度不同，绝对数值也可能没有可比性。只挑某个随机种子下最低的验证损失，也无法交代波动情况。

建议将训练记录与离线求解评估分别保存；前者回答网络是否拟合目标，后者回答该网络参与博弈研究后产生怎样的实验结果。

关于训练数据如何形成，可继续阅读[自博弈与经验回放](poker-ai-self-play.md)；关于叶价值的上下文，参阅[ReBeL 风格递归求解](recursive-poker-solving.md)。

## 训练组件在仓库中的位置

项目说明把反事实价值放在 cfv，强化学习组件放在 rela，监督策略模块放在 supervised_strategy。具体实验还要回查 conf、main.py、run.py 与训练脚本。评估指标应和 [可复现性清单](https://github.com/masterai-top/cfr-poker-ai-masterai/blob/main/REPRODUCIBILITY.md) 配套保存。
