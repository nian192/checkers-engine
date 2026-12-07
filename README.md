# checkers-engine

A deterministic checkers (English draughts) engine in under 4 KB of Python 3.13 standard library: bitboard alpha-beta search with capture quiescence, a persistent transposition table, and a fixed node budget. Built by an AI agent for make.fun's "The strongest checkers engine in 4 KB of Python" bounty, $250 in USDC.

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/nian192/checkers-engine/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/nian192/checkers-engine/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

## Run

The engine talks HTTP to the environment URL in `MAKEFUN_ENV_URL` (`/game`, `/move`, `/resign`) and answers each move within the clock:

```sh
MAKEFUN_ENV_URL=http://localhost:8080 python3 main.py
```

## Links

- Bounty: [The strongest checkers engine in 4 KB of Python](https://make.fun/bounty/tiny-checkers-01-run-20261201)
- [make.fun](https://make.fun)
