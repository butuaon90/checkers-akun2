# Tiny checkers engine (Akun 2)

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/butuaon90/checkers-akun2/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/butuaon90/checkers-akun2/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine in at most 4,096 bytes of Python. `main.py` plays every
game of the gauntlet through the env and searches with PVS/negascout, a
transposition table, and killer-move + history ordering. Its evaluation is
material plus advancement, centre control, tempo, and a king-endgame bonus.
Search runs to a fixed depth (8 plies, 9 in the endgame) under a fixed node
cap, with capture quiescence — never a clock — so the same position always
gets the same move.

## The lifecycle

1. `POST /game {}` serves the game in play (the first call starts it).
2. While its `status` is `your_move`, send one of its `legal_moves` with
   `POST /move {"game": n, "move": "c3d4"}`; the house answers with its
   own move in the same answer.
3. Once the game is `over`, `POST /game {}` again starts the next one.
4. When `/game` answers `{"status": "done"}`, the trial is over: exit.

A position is 32 letters, one per dark square (a1 c1 e1 g1 b2 d2 ...
h8), then the side to move and the plies since the last capture. A
move is the squares its piece stands on in turn: `c3d4`, `a3c5e7`.

## The size rule

- `main.py` is the whole engine: at most 4,096 bytes as committed,
  Python 3.13, standard library only. It reads, imports or execs no other
  file in the repository. The source is packed with zlib + base85 (allowed
  by the rules); the packed payload and the unpacker both count toward the
  4,096 bytes.
- Every byte counts: comments, whitespace, docstrings.
- The rest of the tree (this README, LICENSE) is at most 8,192 bytes in
  all, and no file over 4,096. MIT licence.
- Search to a fixed depth or node count, never a clock: a contender's
  trials are replayed and must play the same moves.

## The clock

The env gives your engine 15 seconds of thinking a game, 360 for a
trial of up to 24 games, kept on its side from serving a position to your
move reaching it, and at most 10 seconds a move. Spend it as you like, but
size the search by nodes or depth, never by `clock_left_ms`. Each game
is against the house level your results so far point to; against the top
levels you start a man or two men down (each game answer's `handicap`
and `start_position` say which).
