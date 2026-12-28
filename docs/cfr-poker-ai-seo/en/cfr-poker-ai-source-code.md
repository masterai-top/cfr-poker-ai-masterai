# CFR Poker AI Source Code: Repository Map and Review Checklist

A repository can contain a solver, learning code, service integration and research utilities without packaging them as one ready-to-run product. MasterAI’s public tree includes C++ and Python components, HUNL game logic, CFR-related computation, counterfactual-value code, training modules, benchmarks and integration folders. Review each layer on its own terms.

## Follow the repository map

Begin with [game/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/game) for poker-state logic and [csrc/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/csrc) for native computation. Then inspect [cfv/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/cfv), [rela/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/rela), [robot/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/robot) and [supervised_strategy/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/supervised_strategy). Engineering directories such as [ipc/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/ipc), [proto/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/proto), [redis/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/redis) and [roomlogic/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/roomlogic) should be checked for actual entry points and dependencies.

## Three checks before download or reuse

1. **Build scope:** identify the intended entry point and which optional services it expects.
2. **Evidence:** separate code that exists from a workflow that has been built and tested on your platform.
3. **Rights:** inspect license files and third-party notices before copying or distributing code.

The repository contains both [LICENSE](https://github.com/masterai-top/cfr-poker-ai-masterai/blob/main/LICENSE) and [License.md](https://github.com/masterai-top/cfr-poker-ai-masterai/blob/main/License.md). Their texts create a licensing ambiguity in the public tree; ask the maintainer which terms apply before redistribution or commercial use. A responsible-use policy does not settle that question.

For reported performance, use the project’s [benchmark protocol](https://github.com/masterai-top/cfr-poker-ai-masterai/blob/main/BENCHMARKS.md). Treat previously listed win rates as project-reported snapshots until the complete method and raw results support an independent reproduction.

Related: [Architecture](cfr-poker-ai-architecture.md) · [Build and reproducibility](poker-ai-reproducibility.md)
