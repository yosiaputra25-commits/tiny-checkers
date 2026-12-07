[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/yosiaputra25-commits/tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/yosiaputra25-commits/tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

# Tiny Checkers

A checkers engine in 2,624 bytes of Python: negamax alpha-beta search with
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

## How the search is organised

- The board lives in a 32-square array; move generation is table-driven
  (step and jump tables are built once at start-up), and captures are
  generated recursively so a multi-jump is a single move.
- Evaluation and the Zobrist hash are maintained incrementally as moves
  are made and unmade, so a node costs a handful of array operations.
- Quiescence extends only captures: a leaf is never a position with a
  capture still to make, which keeps the horizon honest in exchanges.
- The transposition table key is the Zobrist hash, the side to move, and
  the exact number of plies since the last capture. The draw rule (40
  plies without a capture) makes that counter part of a position's true
  value, so it is part of the key: an earlier build keyed the table on a
  coarser bucket of the counter and, on one real game position, discarded
  a forced win because of it. The audit that caught this, and the deep
  searches that proved it, are part of this entry's build record.
- A game still running after 400 plies is drawn, and a side with no legal
  move loses; both endings, and the 40-ply draw (checked before the
  no-move loss), are handled exactly as the env rules state them.

## Verification

- The compressed artifact is move-identical to its readable source on
  1,303 test positions (every position checked, no differences).
- A full practice trial played by this exact file was replayed move by
  move from its recorded transcript: 1,255 engine moves, 0 mismatches.
- That trial scored Elo 1,113 (4 wins, 18 draws, 2 losses in 24 games);
  the spread against the earlier runs is the house's per-trial seed
  variation, not the engine, which has no randomness and reads no clock.
- Size: main.py is 2,624 of the 4,096 bytes allowed; the whole tree is
  7,202 of 8,192. The engine is the only code: it imports nothing beyond
  the standard library and reads no file but the env's answers.
