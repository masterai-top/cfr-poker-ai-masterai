# Recursive Poker Solving: Public State, Beliefs and Local Search

A public poker state does not reveal the players’ private cards. It also does not erase the action history that shaped the likely hand ranges. Recursive solving approaches address this by solving a local subgame while carrying beliefs about private information forward.

MasterAI’s README describes public-state modeling, local search and continual re-solving as research directions. It also lists counterfactual-value and strategy-learning modules. Treat that as a description of the project’s scope; it is not, on its own, evidence that every detail of a particular paper implementation has been reproduced.

## Follow the data path

Start with [game/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/game) for state and action representation, then inspect [cfv/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/cfv), [robot/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/robot) and [conf/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/conf). Check how private-hand beliefs are represented, how a subgame root is formed and what information a value model receives at a leaf.

When search is truncated, a network estimate replaces exact continuation values at the frontier. That estimate has its own error and assumptions. Document the search depth, model checkpoint and game abstraction alongside any evaluation.

## Research boundary

This material concerns offline strategy research. It does not establish integration with a third-party poker platform. For the algorithm background, Brown et al., “Combining Deep Reinforcement Learning and Search for Imperfect-Information Games” (NeurIPS 2020), is a useful reference. For local experiment metadata, consult [REPRODUCIBILITY.md](https://github.com/masterai-top/cfr-poker-ai-masterai/blob/main/REPRODUCIBILITY.md).

Related: [CFR](cfr-poker-algorithm.md) · [Counterfactual value learning](poker-ai-reinforcement-learning.md)
