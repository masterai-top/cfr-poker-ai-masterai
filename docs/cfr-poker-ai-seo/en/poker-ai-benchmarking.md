# Poker AI Benchmarking: Metrics, Opponents and Reproducible Claims

A poker AI benchmark needs more than a win-rate number. Results depend on the game model, stack depth, action abstraction, opponent implementation, seat order, hand sample and aggregation method. Change one of these and the comparison may answer a different question.

## What the repository asks you to record

MasterAI’s [BENCHMARKS.md](https://github.com/masterai-top/cfr-poker-ai-masterai/blob/main/BENCHMARKS.md) specifies commit and environment versions, hardware, configuration, random seeds, game settings, opponent version, hand count, uncertainty and raw artifact locations. It also recommends value-based metrics such as mbb/game or bb/100, decision latency, memory and approximate exploitability where available.

A raw win percentage can mislead when pot sizes vary. Publish the exact metric definition and aggregation method. Rotate seats and use duplicate deals where appropriate. Keep training, validation and final evaluation results separate.

## How to present existing results

The README has previously listed win-rate snapshots against a random bot, a rule-based AI and a CFR baseline. The benchmark document says these values have not been independently reproduced in that documentation update. Describe them as project-reported results until the repository includes enough methodology and raw data to rerun the experiment.

A useful report names the commit, model hash, opponent version, game configuration, sample count, estimate, uncertainty interval and known limitations. Cite the [reproducibility checklist](https://github.com/masterai-top/cfr-poker-ai-masterai/blob/main/REPRODUCIBILITY.md) with the result.

Related: [GTO and exploitability](cfr-poker-algorithm.md) · [Self-play records](poker-ai-self-play.md) · [Build notes](poker-ai-reproducibility.md)
