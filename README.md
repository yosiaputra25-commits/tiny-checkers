[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/yosiaputra25-commits/tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/yosiaputra25-commits/tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

# Tiny Checkers

A checkers engine in 3,397 bytes of Python: negamax alpha-beta search with
iterative deepening, a transposition table, TT/capture-first move ordering
and capture quiescence, over an incremental Zobrist hash and evaluation
(man 100 with advancement/centre/back-rank terms, king 165).

Every move is chosen with a fixed budget of 15,000 nodes — never a clock —
so play is fully deterministic and replays move for move. The whole engine
is `main.py`: it ships as an lzma-compressed payload with its unpacker,
standard library only, and talks to the trial env at `MAKEFUN_ENV_URL`
(`POST /game`, then `POST /move` for each position served).

Measured on the official practice trial: Elo 1,174 and 1,143 in two full
runs against the house ladder, versus the house baseline's 726.
