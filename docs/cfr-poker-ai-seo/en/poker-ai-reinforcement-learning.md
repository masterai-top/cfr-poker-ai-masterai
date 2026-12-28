# Poker AI Reinforcement Learning: Counterfactual Values and Policy Training

Neural networks in a poker project may estimate continuation values, approximate a policy or learn from labels produced by a solver. These objectives are not interchangeable. A lower training loss says little about strategic quality unless the target, normalization, data split and downstream evaluation are known.

## Map the learning components

The repository describes counterfactual-value computation under [cfv/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/cfv), agent and learning components under [rela/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/rela), and supervised policies under [supervised_strategy/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/supervised_strategy). Check the relevant [conf/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/conf) files and entry points to identify the actual objective and tensor conventions.

For a value model, verify player perspective, payoff scale, hand indexing and public-state input. For a policy model, check action ordering, legal-action masks and probability normalization. Similar array shapes do not prove semantic compatibility.

## Make the validation meaningful

Record how self-play data was generated and whether near-duplicate states can appear in both training and validation. Keep network fitting metrics separate from game-level evaluation. Compare checkpoints using the same opponent set and benchmark protocol.

MasterAI’s [REPRODUCIBILITY.md](https://github.com/masterai-top/cfr-poker-ai-masterai/blob/main/REPRODUCIBILITY.md) asks for model hashes, configuration, training settings and machine-readable logs. This makes it possible to tie a reported strategy result to the artifact that produced it.

Related: [Self-play data](poker-ai-self-play.md) · [Recursive solving](recursive-poker-solving.md) · [Benchmark metrics](poker-ai-benchmarking.md)
