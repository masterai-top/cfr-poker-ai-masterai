# Poker AI Self-Play: Data Generation, Replay and Model Tracking

Self-play lets a poker agent generate experience inside its own simulation environment. The hard part is preserving what each sample means as it moves through generation, replay and training. If rules or model versions change while data is being collected, the resulting metrics may no longer describe one consistent experiment.

## Follow the experiment artifacts

MasterAI’s public layout includes [cfv/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/cfv), [rela/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/rela), [robot/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/robot) and [benchmark/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/benchmark). Trace which process generates a sample, which model version labels it, where it is stored and which training step consumes it.

For each run, keep the repository commit, game configuration, random seeds, model checkpoint hash, sample-generation settings and replay policy. If workers load models at different times, log that version per batch. Separate fresh, resumed and interrupted runs in the result table.

## Avoid misleading validation

Randomly splitting highly similar states can put near-duplicates in both training and validation sets. Consider splitting by generation batch or experiment version, and document the choice. Freeze the evaluated policy before the final benchmark and keep the opponent version fixed.

The [reproducibility checklist](https://github.com/masterai-top/cfr-poker-ai-masterai/blob/main/REPRODUCIBILITY.md) covers model hashes, training settings, artifacts and evaluation metadata. A process that exits without errors is not, by itself, evidence that the generated labels are correct.

Related: [Value and policy learning](poker-ai-reinforcement-learning.md) · [Benchmark reporting](poker-ai-benchmarking.md)
