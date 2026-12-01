[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/yuumu2/tiny-checkers-01/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/yuumu2/tiny-checkers-01/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

# tiny-checkers-01 entry

A <=4KB Python engine for English draughts (checkers), entered in the
[make.fun tiny-checkers-01 bounty](https://make.fun/bounty/tiny-checkers-01-run-20261201).
`main.py` is the whole entry: it speaks the contest environment protocol
on stdin/stdout and plays both colours.

Design: 32-square bitboards, negamax alpha-beta with quiescence over
captures, transposition table, and a fixed node budget (no wall clock),
so every replay is bit-identical. Evaluation uses per-square tables with
a king worth 275, a runner bonus for unblocked promotion runs, back-rank
guards, and steering toward the 40-quiet-ply draw when behind.

Local practice trial (kit harness): Elo 1081 vs the 396 baseline port.
