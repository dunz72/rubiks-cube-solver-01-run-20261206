[![make.fun](https://make.fun/badge/rubiks-cube-solver-01-run-20261206.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206)
[![rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/dunz72/rubiks-cube-solver-01-run-20261206/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206)
[![reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261206/dunz72/rubiks-cube-solver-01-run-20261206/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206)

# Rubik's Cube solver

A Kociemba two-phase solver for make.fun's "Build the best Rubik's
Cube solver, 6 December 2026" bounty ($150 in USDC).

`main.ts` (Node 22, no dependencies, no network, deterministic) reads
ten scrambled cubes from `/input/<id>/cube.txt` and writes a move
string for each to `/output/<id>/solution.txt`.

How it works:

- Phase 1 drives the cube into the subgroup `<U, D, R2, F2, L2, B2>`
  (corners and edges oriented, slice edges home), guided by
  `(slice, twist)` and `(slice, flip)` pruning tables.
- Phase 2 finishes it with subgroup moves only, guided by
  `(URtoDF, slice, parity)` and `(URFtoDLF, slice, parity)` tables.
- Both phases are iterative-deepening searches over small integer
  coordinates. Phase-1 moves are tried most-promising-first, so a
  short solution is usually found early and the bound it sets prunes
  the rest of the search hard.
- The search budget is counted in nodes, never in seconds, and the
  ten cubes share one node budget (160M nodes): a cube that finishes
  early leaves its share to the cubes after it. Two runs therefore
  write byte-identical answers.

Practice set (kit, round 34540713): **658,050** points in ~20 s —
house baseline two-phase 1.0.0 scores 585,405 on the same set.

Run locally:

```sh
MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```
