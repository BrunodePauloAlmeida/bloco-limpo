# Roadmap

## Where this is going

An original falling-block game with a solver that can say, for any position, whether the board can be cleared, how likely it is with the pieces still to come, and the shortest way to play it.

## Constraints

- The workspace desktop has no internet; everything runs locally.
- Original rules, pieces and look, written down in docs before the engine is built.
- No machine learning.

## Phases

### 1. Rules engine
- [ ] Written ruleset: pieces, board size, rotation and kick table, hold, preview, bag randomiser
- [ ] Engine with rules as data; deterministic bag from a seed

### 2. Movement and inputs
- [ ] All reachable placements of a piece, including kicks and soft drop
- [ ] Fewest key presses per placement by breadth-first search
- [ ] Independent simpler reachability search for checking

### 3. Full-clear solver
- [ ] Search with pruning and position memory, with hold
- [ ] Brute-force reference on small boards

### 4. Exact odds
- [ ] Exact sum over every order of the remaining bag
- [ ] Sampling check on large bags

### 5. Opening book
- [ ] All first bags solved and stored compactly
- [ ] Check against the live solver

### 6. The game
- [ ] Browser game with hints, odds and the input trainer

## Done means

- The solver equals brute force on every board of up to 4 rows with up to 6 pieces.
- Reachable placements equal the independent search on 100,000 random positions.
- Exact odds equal brute-force enumeration on all bags of up to 7 pieces, and agree with 100,000 sampled bags within sampling error on larger cases.
- Key-press counts equal the reference search on 10,000 positions.
- A 4-row board with 10 pieces known is solved in under 1 second.
- The opening book covers every first bag and agrees with the live solver on all of them.

## Open decisions

- The piece set and board width of the default ruleset.
- Whether the held piece may be swapped more than once per piece.
- What counts as one key press (for example, holding a direction to the wall).

## Later

- A second ruleset loaded from a file, to show the engine is general.
- Puzzle mode: positions with a guaranteed full clear, rated by difficulty.
