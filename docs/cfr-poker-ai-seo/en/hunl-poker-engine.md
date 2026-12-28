# HUNL Poker Engine: Rules, State and Action Abstraction

Heads-up no-limit Texas Hold’em is a two-player, imperfect-information game. The public state includes shared cards and the action history; each player also holds private cards. A solver needs a consistent representation of both. A convenient tree is not useful if it permits illegal actions or settles terminal rewards from the wrong player’s perspective.

## What to inspect in the game model

The repository maps poker rules and state handling to [game/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/game). Check how it represents streets, player to act, commitments, legal action sizes and terminal conditions. In HUNL, button and blind positions affect action order; preflop and postflop order should be verified independently.

No-limit betting creates a large action space. Research implementations often use a finite action abstraction to keep search manageable. That choice changes the game being solved, so benchmark comparisons need to record the abstraction and effective stack depth.

## Useful regression cases

- No card is assigned to two locations.
- The action sequence and player-to-act field agree.
- A fold ends the hand without further betting.
- Ties split the terminal value as the model specifies.
- All-in and short-stack states preserve chip conservation.

These are review cases, not a claim that every case is covered by the current tests. Check [tests/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/tests), the active configuration in [conf/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/conf), and the exact commit you intend to study.

The repository’s stated focus is HUNL research. Do not infer multiplayer support or every possible betting size from the project name alone.

Related: [CFR solver](cfr-poker-algorithm.md) · [Repository architecture](cfr-poker-ai-architecture.md)
