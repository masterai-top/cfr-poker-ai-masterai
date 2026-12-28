# Heads-Up No-Limit Poker AI: Modeling the Game Before the Policy

Heads-up no-limit (HUNL) poker reduces the number of participants to two, but it remains a large imperfect-information game. Hidden cards, betting history and position all affect what a strategy can infer. A policy is only as sound as the state and payoff model used to train or evaluate it.

## State details worth checking

The repository points to [game/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/game) for poker rules and state handling, [conf/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/conf) for experiment settings and [tests/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/tests) for checks. Verify public cards, player-to-act, committed chips, legal actions and terminal utility. Button and blind positions can change action order between preflop and later streets.

Because no-limit betting permits many sizes, a research system may use an action abstraction. Record that abstraction and the effective stack depth in every benchmark. Do not infer support for multiplayer tables or every bet size just from “Texas Hold’em” in a repository title.

## A compact review list

Check that cards cannot duplicate, folds terminate the hand, ties use the intended split, and all-in transitions conserve chips. Then compare a small state by hand with the engine output. The current test suite and configuration should be checked at the same commit as the benchmark.

Related: [HUNL engine map](hunl-poker-engine.md) · [CFR strategy](cfr-poker-algorithm.md)
