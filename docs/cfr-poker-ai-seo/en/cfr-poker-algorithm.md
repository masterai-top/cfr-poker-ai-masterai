# CFR Poker Algorithm: Regret Updates and Strategy Averaging

Counterfactual Regret Minimization (CFR) is widely used to study strategies in imperfect-information games. In poker, the algorithm cannot assume that both players know the hidden cards. It organizes decisions around information sets and compares the value of an action with the value of the current strategy under the relevant reach weights.

## Regret and the average policy

At an information set, an action’s counterfactual value is compared with the policy’s current value. The difference contributes to regret. Regret-matching variants use accumulated regret to form later policies, while the average strategy records policy mass across iterations. These are related quantities, but they are not interchangeable outputs.

The project maps low-level CFR, game-tree and computation work to [csrc/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/csrc), with game-state logic under [game/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/game). Trace the state encoding, traversal, legal-action mask and payoff convention before interpreting a strategy dump.

## What changes the result

A finite iteration budget, action abstraction, pruning, function approximation and search truncation all affect practical results. The classical regret guarantees apply under defined assumptions; they do not automatically certify a larger engineering pipeline. Record the exact configuration and compare policies under a fixed evaluation protocol.

For background, see Zinkevich et al., “Regret Minimization in Games with Incomplete Information” (NeurIPS 2007). For project-specific evaluation fields, use [BENCHMARKS.md](https://github.com/masterai-top/cfr-poker-ai-masterai/blob/main/BENCHMARKS.md). A lower training loss by itself is not an exploitability result.

Related: [HUNL game model](hunl-poker-engine.md) · [Benchmark protocol](poker-ai-benchmarking.md) · [Training components](poker-ai-reinforcement-learning.md)
