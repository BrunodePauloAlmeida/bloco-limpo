# Bloco Limpo

**An original falling-block puzzle game with its own pieces, board and rules, and a solver that finds the sequence of moves that clears the whole board, computes the exact chance of a full clear with the pieces still to be drawn, and shows how to do it with the fewest key presses.**

In falling-block games, the rarest and most satisfying moment is clearing the board completely. Whether it is possible depends on the pieces you have, the one you are holding, and the ones still to come from the shuffled bag. Bloco Limpo ("clean block") is an original game built around that moment: a rules engine, a solver that proves when a full clear exists, an exact probability over every possible order of the remaining pieces, and a trainer that teaches the shortest way to place each piece.

## The hard problem

1. **A rules engine.** Gravity, rotation with wall kicks defined in a table, a held piece, a preview, line clears, and a shuffled-bag randomiser. Rules are data, so other piece sets and board widths can be loaded.
2. **The full-clear solver.** Search over placements with pruning (heights, parity and hole arguments) and memory of positions already seen, including the held piece.
3. **Exact odds.** The chance that a full clear is reachable from the current position, summed exactly over every order the remaining bag can come in, not estimated by sampling.
4. **Shortest inputs.** The fewest key presses to reach each placement, by breadth-first search over moves, rotations and kicks.
5. **Opening book.** Precomputed answers for every possible first bag, stored compactly and checked against the live solver.
6. **The game.** Playable in the browser, with the solver's hint, the odds and the input trainer.

## How it is checked

- The solver equals brute force on all small boards.
- Reachable placements equal those of an independent, simpler search.
- Exact odds equal brute-force enumeration on small bags, and agree with sampling on large ones.

Exact targets are in [ROADMAP.md](ROADMAP.md).

## Rules this project follows

- Original game: own name, own piece set, own board and rotation table, own look. It is not affiliated with any commercial falling-block game, and no artwork, sound or rule text from one is used.
- No machine learning: search and counting.
- Deterministic: the same seed gives the same bag.

## Status

Starting point only. See [ROADMAP.md](ROADMAP.md) and [docs/research.md](docs/research.md).

## Built with

TypeScript on Node 22 for the engine and solver, and the same code in the browser for the game.

## Setup

```bash
npm test
```

## License

MIT. See [LICENSE](LICENSE).
