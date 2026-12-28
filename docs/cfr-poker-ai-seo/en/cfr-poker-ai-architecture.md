# MasterAI CFR Poker AI Architecture: Solver, Learning and Services

The repository spans both research code and engineering integration. Understanding where those responsibilities meet helps a reader distinguish an algorithm module from a complete application path.

## Research components

The README points to [game/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/game) for poker rules and state, [csrc/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/csrc) for C++ CFR and tree computation, [cfv/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/cfv) for counterfactual values, [rela/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/rela) for learning-agent components and [supervised_strategy/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/supervised_strategy) for supervised policies. [robot/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/robot) and [benchmark/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/benchmark) add strategy and evaluation context.

## Engineering boundaries

The tree also includes [ipc/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/ipc), [proto/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/proto), [redis/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/redis) and [roomlogic/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/roomlogic). These names indicate communication, protocol, storage and room-logic areas; the actual runtime relationship must be traced through entry points and configuration. A folder’s presence does not show that all services start as one tested deployment.

When changing shared state encodings, test both the C++ and Python sides. For service changes, check protocol compatibility, configuration and failure behavior separately from solver quality. Keep secrets and real user data out of research environments.

Related: [Source map](cfr-poker-ai-source-code.md) · [Build and reproducibility](poker-ai-reproducibility.md)
