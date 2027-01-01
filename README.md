# Gács's theorem on reliable memory in one dimension

A Lean 4 proof of two theorems of Peter Gács (*Reliable cellular automata with self-organization*,
[arXiv:math/0003117v2](https://arxiv.org/abs/math/0003117v2)): there is a one-dimensional probabilistic cellular automaton with
nearest-neighbour interaction which remembers a message for ever in the presence of noise, from a start in which all cells
are in the same state; and the same is true in continuous time. As a corollary the positive rates conjecture is refuted.

The theorems, the construction and the plan of the proof are those of Gács. The automaton is a modified version of his.

[![Palomar](https://data.palomar-registry.org/badges/PALOMAR-2027-01-01-000214.svg)](https://palomar-registry.org/entry.html?id=PALOMAR-2027-01-01-000214)

- Paper: *A machine-checked proof of Gács's theorem on reliable memory in one dimension*, on Zenodo
  ([doi:10.5281/zenodo.25665129](https://doi.org/10.5281/zenodo.25665129)) and on Hexagon
  ([hexagon:2612.10783](https://hexagonmath.org/2612.10783v1)); also in this repository, [`manuscript/reliable-memory.pdf`](manuscript/reliable-memory.pdf)
- Palomar registry: [PALOMAR-2027-01-01-000214](https://palomar-registry.org/entry.html?id=PALOMAR-2027-01-01-000214&version=1),
  for commit [`b768293`](https://github.com/andywalters47/reliable-memory/tree/b768293bce3a15d01b15ca559da3ab2be9e4be51)

## What is proved

| Theorem | Statement | Lean |
|---|---|---|
| A (Gács 3.1) | For every `c > 1` there is an automaton on the infinite line such that, for all noise of a small level `ε`, a read at time `n ≥ 1` is wrong with probability less than `n^(-c) + C ε`. The noise may depend on the past. | `Memory.theoremA` |
| B (3.1, finite space) | One automaton serves the line and all rings with `N ≥ N₀` cells. The bound on a ring has the further terms `C N^(-c)` and `C n ε^h₀(N)`, with `h₀(N) = c₂^√(log N)`. | `Memory.theoremB` |
| C | An automaton with positive rates and two different invariant measures: Problem 18 of the Mathathon. | `Mathathon.P18.exists_positiveRates_two_invariant_measures` |
| D (Gács 3.2) | Continuous time, independent cells: for every `c > 0` one rate matrix has the bound `t^(-c) + C ε` under every `ε`-perturbation of its rates. | `Memory.theoremD` |
| E | For every `β < 1` there is an automaton whose error is at most `ε^β` at each site and time, in discrete and in continuous time. This is not stated in the source. | `Memory.theoremE`, `Memory.theoremE'` |

`Challenge.lean` states all of this with the definitions one has to read, from Mathlib only. `Solution.lean` has the proofs.
`formalization.yaml` lists the differences from the source, among them the time factor on rings and the modified rule for the
growth of colonies, and says how the work was done.

## Check it

Lean 4.36.0, Mathlib `fc4f59e577fe`.

    lake exe cache get
    lake build
    lake comparator

`lake build` compiles the proofs and checks that they use only the axioms `propext`, `Classical.choice` and `Quot.sound`.
`lake comparator` checks that the proofs prove exactly the statements in `Challenge.lean`. It needs Linux and `bwrap`.
The six warnings about `sorry` belong to `Challenge.lean`, which states the theorems without proofs.

On 26 December 2026 all 6,441 files were built from source, with Mathlib as compiled from source the day before, and `lake comparator` was run in its sandbox on the result. Two
kernels replayed the whole proof and accepted it: `con-ron` (167,191 declarations) and Lean's own. The logs are in `checks`:

| File | Content |
|---|---|
| `clean.out` | the run, step by step |
| `build-messages.txt` | messages of the build, with the axioms of the theorems |
| `compare.log` | output of `lake comparator` |
| `comparator-conron.json` | its configuration, with `con-ron` as a further kernel |
| `clean.sha256` | checksums of all Lean files (`shasum -a 256 -c checks/clean.sha256`) |

## Where to look

| File | Content |
|---|---|
| `Challenge.lean` | all definitions and statements |
| `Paper/Results.lean`, `Paper/SmallNoise.lean` | the theorems |
| `Paper/Cone.lean`, `Paper/ConeRates.lean` | a wrong state needs an error in its light cone |
| `Paper/Continuous.lean` | the process in continuous time exists and is unique |
| `Paper/Examples.lean` | examples which show where an auxiliary statement needs a condition |
| `Race/Follow.lean`, `Race/Ascent.lean`, `Race/Climb.lean` | the new part of the proof of growth |
| `manuscript/reliable-memory.pdf` | the paper: the construction, the new arguments, and all differences from the original of which we are aware |

This is the version in Lean's module format, the second one described in Section 10 and Appendix D of the paper. It proves the same
theorems with the same definitions as the first. Proofs are not exported from their files, and in five files some proof steps are
worded differently, because `con-ron` could not finish them in the original form: `LetterRead`, `ReceiptFusionPick`, `Named` and
`Deployed` in `Gacs/Paper/Frontier`, and `Race/Edges.lean`.

The Lean code was written by AI agents under the author's direction; see Section 11 of the paper.

## Licence

CC0 1.0 (`LICENSE`), except for the file and the statement named in `NOTICE`, which are under the Apache License 2.0, and the
paper with its LaTeX source in `manuscript`, which is under CC BY 4.0.
