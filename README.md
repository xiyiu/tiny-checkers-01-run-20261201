[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/xiyiu/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/xiyiu/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

# checkers-4k

A 4KB Python checkers engine for make.fun's tiny-checkers-01.

`main.py` is the whole engine (LZMA-packed, see `engine.py` in the build
notes): bitboards, PVS + LMR + transposition table + killer/history
ordering, fixed node budget (never a clock), quiescence through forced
captures, a king-endgame table (2K/3K vs 1K is a forced win in <=34 ply,
exact retrograde solve), and a leaf bitboard pre-test so leaves skip full
move generation. It plays 8x8 English draughts (OpenSpiel dialect) against
the house ladder through the env at `MAKEFUN_ENV_URL`.

Build: the readable source is `engine.py`; `main.py` was produced by
`makefun compress engine.py --out entry/main.py` inside the recorded
build session. Deterministic: same position, same move, every time.
