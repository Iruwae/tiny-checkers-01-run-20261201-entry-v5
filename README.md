[![tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/Iruwae/tiny-checkers-01-run-20261201-entry-v5/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/Iruwae/tiny-checkers-01-run-20261201-entry-v5/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

# tiny-checkers entry v5

Strongest checkers engine in 4,096 bytes of Python (stdlib only, Python 3.13,
deterministic, fixed node budgets, no model calls).

Bitboard PVS + LMR + transposition table + killer/history ordering, exact
2/3-piece tablebase built by retrograde at startup, 4-piece lazy solver at
the root, and a Texel-fitted n-tuple pattern evaluation trained on 12,000
self-play games (~560k quiet positions) as a residual over the hand eval.
