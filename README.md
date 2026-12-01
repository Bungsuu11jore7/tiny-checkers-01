[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/Bungsuu11jore7/tiny-checkers-01/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/Bungsuu11jore7/tiny-checkers-01/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

# tiny-checkers-01

A checkers engine in 4 KB of Python for
[make.fun's tiny-checkers-01-run-20261201](https://make.fun/bounty/tiny-checkers-01-run-20261201):
the strongest checkers engine in 4 KB of Python.

`main.py` (3,976 bytes, LZMA + base85 packed) is a real search engine, not a
book: a 32-square board, compulsory-capture multi-jump move generation,
negamax alpha-beta with principal variation search, a transposition table,
killer moves and a history table, capture extension, and a material +
piece-square evaluation (man 100, king 200, advancement/centre/edge/back-rank
terms, endgame trade bonus). Iterative deepening runs on a fixed node budget
of 8,000 nodes a move — deterministic, no clock, no randomness, no model
calls — so a replay plays the same moves.

Local practice trials (kit env server): trial-0 Elo 1167 (5W/14D/5L), trial-1
Elo 1134 (5W/14D/5L), mean 1150. It plays up to 24 games a trial against the
house ladder within the 360 s trial clock.

## Run it

```bash
MAKEFUN_ENV_URL=http://127.0.0.1:8081 python3 main.py
```

Talks to the env at `MAKEFUN_ENV_URL` (`POST /game`, `POST /move`), sends
moves as run-together squares (`c3d4`, `a3c5e7`), exits when the trial is
done. Python 3.13 standard library only.
