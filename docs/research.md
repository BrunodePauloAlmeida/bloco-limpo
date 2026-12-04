# Research notes

Facts checked on 4 December 2026.

## Why the game must be original

- Tetris Holding, LLC v. Xio Interactive, Inc., 863 F.Supp.2d 394 (D.N.J. 2012): the court held that a game's look and feel can be protected by copyright. Xio's game Mino copied Tetris on purpose; the court found it infringed even though standard gameplay ideas are not protected, because it was substantially similar in its art style and other elements of expression.
- Earlier cases such as Data East USA v. Epyx allowed games built on similar ideas, since copyright protects expression, not ideas.
- So Bloco Limpo uses its own name, piece set, board size, rotation and kick table, randomiser details and visual style. The general idea of a falling-block puzzle and of searching for a full clear is not copied expression.

## Methods (standard techniques)

- Breadth-first search over a state graph for the fewest key presses.
- Depth-first search with pruning and a transposition table for the full-clear solver.
- Exact probability by summing over all permutations of the remaining bag, with memoisation over shared prefixes.

The ruleset itself is written in this repository before the engine is built.
