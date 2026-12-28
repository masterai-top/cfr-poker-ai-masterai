# Texas Hold’em AI Source Code: A Researcher’s Guide

Poker AI code is easier to assess when the game model and the research claims are kept separate. MasterAI describes a heads-up no-limit Texas Hold’em (HUNL) research system built around CFR, self-play, counterfactual values and offline evaluation. That scope is useful to state up front: a solver experiment, a training pipeline and a player-facing poker service have different requirements.

## Start with the game and the solver

The README maps game-state logic to [game/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/game) and C++ search and computation to [csrc/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/csrc). Read those boundaries before looking at model training. A policy result is only meaningful if card encoding, legal actions, terminal rewards and player perspective agree across the modules.

The learning side is described through [cfv/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/cfv), [rela/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/rela) and [supervised_strategy/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/supervised_strategy). The repository also includes [benchmark/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/benchmark) and [tests/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/tests), which are the right places to check how a claim is evaluated.

## What to verify before relying on a result

Check the game variant, stack depth, action abstraction, opponent version, sample count and metric. Win rate alone can hide large pot-size variance. The project’s [benchmark protocol](https://github.com/masterai-top/cfr-poker-ai-masterai/blob/main/BENCHMARKS.md) calls for the commit, environment, seeds, hardware, uncertainty estimate and raw artifacts.

This repository is positioned for offline research and lawful software development. Its README does not establish that every module forms a production-ready service or that reported experiments have been independently reproduced. For a build or evaluation, record the exact commit and follow [REPRODUCIBILITY.md](https://github.com/masterai-top/cfr-poker-ai-masterai/blob/main/REPRODUCIBILITY.md).

Related: [CFR algorithm](cfr-poker-algorithm.md) · [HUNL game model](hunl-poker-engine.md) · [Benchmark reporting](poker-ai-benchmarking.md)
