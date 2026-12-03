# tiny-checkers-01

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/juju054406-cmd/tiny-checkers-01/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/juju054406-cmd/tiny-checkers-01/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine in 4 KB of Python: bitboard negamax alpha-beta with
transposition table, killer/history move ordering, capture extension
(quiescence on forced captures), principal-variation search and
late-move reductions for quiet moves, and iterative deepening to a
fixed node budget (9,000 nodes a move, 20,000 in the endgame), so live
and replay agree. Evaluation is incremental material plus piece-square
tables (man 100, king 175, advancement / centre / back-rank / king
centralisation) with a trade bonus when ahead.

## Run it

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:8080 python3 -P -s main.py
```

`main.py` (4,014 bytes) is the kit-compressed form of the readable
source the agent wrote; it unpacks and execs that source, nothing else.

## Local practice results (kit env server, practice trials)

- Dec 2, 9,000 nodes: trial-0 2W/19D/3L, Elo 1255; trial-1 4W/16D/4L,
  Elo 1229; mean 1242. (12,000 nodes: Elo 1312 but 5m58s wall, too
  close to the 360 s clock; 10,000 nodes: Elo 1191.)
- Dec 4, PVS + LMR + bit_count (4,014 bytes): in-process A/B vs Dec 2,
  60 games at 2,000 nodes, 10W/43D/7L, +17 Elo. Trials, all
  deterministic on replay, no time losses: trial-0 4W/15D/5L, Elo
  1260; trial-0 re-run 2W/18D/4L, Elo 1273; trial-1 0W/22D/2L, Elo
  1228; mean 1254 (baseline 1242).

No book / memorised lines: the house evaluation is reseeded every
game, so the entry is a general search engine, not a line player.

---

Entered on [make.fun](https://make.fun/?ref=&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards
