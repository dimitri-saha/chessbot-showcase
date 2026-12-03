# Engine

ChessBot's main engine is written in C and speaks UCI, the standard protocol chess GUIs and testing tools use. It uses well-known alpha-beta techniques from open chess-programming literature; the implementation and its tuned values are private.

## Board and move generation

- Bitboard board representation with magic-bitboard sliding-piece attacks
- Incrementally updated Zobrist hashing and evaluation
- Move generation verified with perft counts on standard test positions

## Search

- Principal variation search with iterative deepening and aspiration windows
- Transposition table with depth-aware replacement, also used in quiescence search
- Null-move pruning, reverse futility pruning, futility pruning and late-move pruning
- Late-move reductions adjusted by move history
- Check extensions and singular extensions
- Static exchange evaluation (SEE)
- Move ordering with killer moves, history and continuation history
- Repetition draw detection
- Multi-core search: every thread searches the root and they share the transposition table
- Pondering on the opponent's time
- Time management that thinks longer when the score drops sharply

## Evaluation

- Tapered middlegame / endgame piece-square evaluation
- Pawn structure: passed, isolated and doubled pawns
- Passed pawns valued by king distance in the endgame
- Rooks on open and half-open files
- Knight and bishop outposts
- Piece mobility

## How changes are accepted

Each search or evaluation change was tested with an SPRT match (new engine against the previous version, paired openings, pentanomial statistics) and merged only if the test accepted a real gain. Some ideas were tried and rejected this way, including automated evaluation tuning.

## Difficulty levels

Levels run from 400 to 2200 in steps of 200, plus Max (full strength). Weaker levels add controlled error to their move choice, so they make human-like mistakes instead of just searching less deeply. A calibration tool sets each level's error by playing it against Elo-capped Stockfish until it scores near its target rating; levels below Stockfish's minimum rating are calibrated against the level above.
