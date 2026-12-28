# Poker Monte Carlo Evaluation: Equity, Sampling and Runtime

Monte Carlo sampling estimates probabilities or expected values by repeatedly drawing legal outcomes. In poker, “legal” is a substantive constraint: known private and public cards must be removed from the deck, and the range model for unknown cards must be stated.

An equity estimate often counts a win as 1, a tie as 0.5 and a loss as 0, then averages the score over sampled deals. That is a showdown-share estimate under the chosen range assumptions. It is not, by itself, a betting strategy, a postflop action model or an equilibrium result.

## Check implementation consistency

MasterAI lists C++ computation in [csrc/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/csrc), alongside Python modules and benchmark tooling. When comparing native and Python paths, verify card IDs, tie handling, payoff scale, seed behavior and the exact number of samples. A small enumerable case is useful for checking correctness before timing a larger run.

Finite sampling creates uncertainty. More samples reduce random noise under the sampling assumptions, but do not fix a biased range or a mismatch in the game model. Report an uncertainty estimate and the conditions under which it was computed.

## Runtime claims need context

Benchmark throughput depends on compiler, hardware, thread count, input size and build flags. Record these with the result, along with mean and tail latency where relevant. The project’s [benchmark protocol](https://github.com/masterai-top/cfr-poker-ai-masterai/blob/main/BENCHMARKS.md) provides a reporting checklist.

Related: [HUNL model](hunl-poker-engine.md) · [Benchmark protocol](poker-ai-benchmarking.md)
