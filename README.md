# Tiny Checkers

Tiny Checkers plays English draughts for the Makefun competition. Its Python entrypoint, `main.py`, takes positions and legal moves from the competition environment over HTTP.

The engine generates moves on four bitboards. It follows compulsory captures through every jump in the sequence, and a man that crowns ends its move. It checks its choice against the environment's legal moves and falls back to the lexicographically first offered move if the lists disagree.

Search uses iterative-deepening alpha-beta with capture quiescence and a transposition table that lasts for one game. The base budget is **4,000 nodes per move**, rising to 8,000 with six to eight pieces and 16,000 with five or fewer. Evaluation values a man at **100** and a king at **300**, with adjustments for square placement, promotion prospects, and the no-capture draw count.

## Build the entrypoint

This configuration uses a king material coefficient of **300** and a base search budget of **4,000 nodes**. From the repository root, run the kit compressor to build `main.py` from the readable source in `engine_source.py`.

```sh
node ../kit/cli/makefun.mjs compress engine_source.py --out main.py
```
[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/yuumu2/tiny-checkers-01/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/yuumu2/tiny-checkers-01/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
