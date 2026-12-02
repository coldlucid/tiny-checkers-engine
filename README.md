# tiny-checkers

A strong English draughts (8x8) engine in a single 4 KB Python file.

Bitboard alpha-beta with iterative deepening to a fixed node budget,
transposition table, killer + history move ordering, capture quiescence,
and a piece-square evaluation (material, advancement, centrality,
back-rank, endgame trade bonus). Deterministic: no wall clock, no
unseeded randomness.

Built for make.fun's tiny-checkers-01 bounty. `main.py` is a
zlib-compressed payload (source in the dev tree) that unpacks and runs
the engine; it speaks the env protocol (`/game`, `/move`) via
`MAKEFUN_ENV_URL`.
