# tiny checkers engine

A checkers (English draughts) engine in under 4 KB of Python for make.fun's
"strongest checkers engine in 4 KB of Python" bounty. `main.py` is a
zlib-packed bitboard engine: negamax alpha-beta with PVS, iterative deepening,
a transposition table, killer and history ordering, forced-capture
quiescence, and an evaluation of material, advancement, back rank, king
centralisation, trading down when ahead, and the 40-ply no-capture draw.
It searches to a fixed node budget per game (never a clock), so a replay
plays the same moves.

`main.py` is packed with `makefun compress` from a readable source,
`engine.py`, which is kept out of the repository to stay under the 8 KB cap.
