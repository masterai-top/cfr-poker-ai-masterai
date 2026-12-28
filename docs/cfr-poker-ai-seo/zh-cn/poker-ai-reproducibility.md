# 德州 AI 源码本地构建与离线实验检查

本页是 MasterAI CFR Poker AI 的环境审查和复现准备指南。仓库包含 Python 实验模块、C++ 组件、历史训练脚本及可配置的模型路径。没有一份已经验证的锁定依赖清单时，不建议直接指定某个 CUDA 或 PyTorch 版本，更不要假设执行一个脚本就能完成全部安装。

## 1. 下载源码并记录版本

```bash
git clone https://github.com/masterai-top/cfr-poker-ai-masterai.git
cd deep-holdem-ai
git rev-parse HEAD
git status --short
```

这些命令用于获取公开源码、确认提交版本和工作目录状态。Git 或仓库访问失败时，应先排查网络与仓库可访问性，而非直接改动代码。

## 2. 先清点本机环境

```bash
python --version
cmake --version
git --version
```

Windows、Linux、WSL 的原生编译器配置可能不同。应检查源码和构建脚本采用的 C++ 标准、Python 绑定方式以及编译输出位置。在安装任何模型训练依赖之前，建议使用独立 Python 环境，并记录实际安装版本。

根据项目说明，需要审查 Python、PyTorch、CMake、编译器及部分实验的可选 Redis 配置；是否全部需要安装，取决于准备运行的模块。

## 3. 查找配置和测试入口

先浏览 [conf/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/conf)、[cmake/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/cmake) 和 [tests/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/tests)。仓库根目录还有 `main.py`、`run.py`、`train.sh`、`train_debug.sh` 等文件；执行前先阅读参数、输入路径和外部服务依赖。

如果本机已按当前源码的要求准备好依赖，可以用 pytest 的收集功能了解测试项目（收集过程会加载测试模块）：

```bash
python -m pytest --collect-only tests
```

此命令是检查建议，不代表已经成功运行。若报错，先处理导入、依赖和原生模块问题，再按实际测试文件执行。不要为消除测试报错而删除测试或修改断言。

## 4. 常见环境问题

| 现象 | 首先核查 |
|---|---|
| ModuleNotFoundError | 环境是否激活，依赖或绑定是否存在 |
| 原生模块加载失败 | Python ABI、编译架构、动态库路径 |
| 模型路径不存在 | 权重文件交付范围、配置路径 |
| 训练过程退出 | 日志、设备配置、内存及样本格式 |
| 配置涉及 Redis | 是否为当前实验必要组件及本地连接设置 |

避免直接执行未审阅的发布或部署脚本，也不要把历史配置中的凭证复制到公开文档。

## 5. 最小验收顺序

建议先检查牌型与游戏规则，再检查小规模算法测试、数据格式和模型加载，最后验证离线实验输出。保留终端日志、提交号及所有关键配置，便于随后复查。

更多背景：[源码能力与交付范围](cfr-poker-ai-source-code.md) · [模块架构](cfr-poker-ai-architecture.md) · [项目部署检查表](https://github.com/masterai-top/cfr-poker-ai-masterai/blob/main/REPRODUCIBILITY.md)。

## 优先沿复现清单核查

仓库已经提供 [REPRODUCIBILITY.md](https://github.com/masterai-top/cfr-poker-ai-masterai/blob/main/REPRODUCIBILITY.md)，其中包含环境版本、硬件、参数、数据、训练和评估记录要求；[BENCHMARKS.md](https://github.com/masterai-top/cfr-poker-ai-masterai/blob/main/BENCHMARKS.md) 定义结果报告字段。README 还提示 LICENSE 与 License.md 的许可歧义，应在使用和分发前核对。这里只给出审阅顺序，不代表已在特定机器上构建成功。
