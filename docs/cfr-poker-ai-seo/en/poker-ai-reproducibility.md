# Poker AI Reproducibility: Build, Train and Evaluation Checklist

A reproducible poker-AI result starts by identifying the exact code and environment. MasterAI contains C++, Python, shell scripts, Protobuf, Redis integration and historical components, so a command copied from a README should be inspected before it is run.

## Record the environment and artifacts

The repository’s [REPRODUCIBILITY.md](https://github.com/masterai-top/cfr-poker-ai-masterai/blob/main/REPRODUCIBILITY.md) asks researchers to record the commit, operating system, compiler, Python, CMake, CUDA, PyTorch, Redis, Protobuf and dependency versions. It also calls for hardware details, configuration files, seeds, game rules, training data, checkpoint hashes and machine-readable logs.

Inspect [conf/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/conf), [cmake/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/cmake), [tests/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/tests), plus the actual arguments accepted by main.py, run.py and training scripts. Start with a small offline test in an isolated environment before committing substantial compute.

## Keep build claims precise

A script existing in the repository does not show that it works on every operating system or dependency version. Record failures and environment changes rather than silently editing assertions or deleting tests. Keep credentials and real user data out of the experiment.

The repository also contains both LICENSE and License.md with conflicting license text. Confirm the applicable terms before reuse or distribution. For performance reporting, follow [BENCHMARKS.md](https://github.com/masterai-top/cfr-poker-ai-masterai/blob/main/BENCHMARKS.md) and state whether each result is project-reported, reproduced, estimated or incomplete.

Related: [Benchmark fields](poker-ai-benchmarking.md) · [Architecture map](cfr-poker-ai-architecture.md)
