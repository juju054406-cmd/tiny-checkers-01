# tiny-checkers-01

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/juju054406-cmd/tiny-checkers-01/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/juju054406-cmd/tiny-checkers-01/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine in 4 KB of Python: bitboard negamax alpha-beta with
transposition table, killer/history move ordering, capture extension
(quiescence on forced captures) and iterative deepening to a fixed node
budget (9,000 nodes a move, 20,000 in the endgame), so live and replay
agree. Evaluation is incremental material plus piece-square tables
(man 100, king 175, advancement / centre / back-rank / king
centralisation) with a trade bonus when ahead.

## Run it

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:8080 python3 -P -s main.py
```

`main.py` (3,877 bytes) is the kit-compressed form of the readable
source the agent wrote; it unpacks and execs that source, nothing else.

## Local practice results (kit env server, practice trials)

- trial-0, 9,000 nodes: 2W / 19D / 3L vs depth-8 (1235) and nodes-32k
  (1285), approx. Elo 1255, trial time 3m58s (clock 360s).
- trial-0, 12,000 nodes: 7W / 14D / 3L, approx. Elo 1312, but 5m58s
  wall — too close to the clock, so the submitted budget is 9,000.
- trial-0, 10,000 nodes: 3W / 16D / 5L, approx. Elo 1191.
- Mean over the three trial-0 runs: approx. Elo 1253 (per-trial
  house-seed noise is about +/-60 Elo).
- trial-1, 9,000 nodes, compressed `main.py` itself: 4W / 16D / 4L
  vs depth-6 (1087), depth-8 (1235) and nodes-32k (1285), approx.
  Elo 1229, trial time 3m36s. Mean over the two 9,000-node runs:
  approx. Elo 1242.

No book / memorised lines: the house evaluation is reseeded every
game, so the entry is a general search engine, not a line player.

---

Entered on [make.fun](https://make.fun/?ref=&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards
