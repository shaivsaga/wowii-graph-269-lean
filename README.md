# Formalization of Zhu and Wang's counterexample to WOWII Conjecture 269

This repository provides a compact, self-contained Lean 4 / Mathlib formalization of **Qirui Zhu and Jiayuan Wang's 170-vertex $C_4$-free algebraic counterexample** ([doi:10.5281/zenodo.24724578](https://doi.org/10.5281/zenodo.24724578), cited in `FormalConjectures/WrittenOnTheWallII/GraphConjecture269.lean`), proving `WrittenOnTheWallII.GraphConjecture269.conjecture269`.

Four hub vertices form a total dominating set ($\gamma_t(G) \le 4$), while an explicit 1-Lipschitz distance metric and symbolic block summation over the 166-vertex center give $\operatorname{dist}_{\mathrm{avg}}(C) = 41087 / 13695 > 3$, yielding $\lceil 1 + \operatorname{dist}_{\mathrm{avg}}(C) \rceil \ge 5 > 4$.

## Formalized declarations

| Kind | Declaration |
| --- | --- |
| Theorem | `WrittenOnTheWallII.GraphConjecture269.conjecture269` |
| Definitions | `SimpleGraph.IsTotalDominating`, `SimpleGraph.totalDominationNumber`, `SimpleGraph.distAvgSet` |

## Verification

Run `./verify.sh` at root (`v4.33.1`) or inside `palomar/` (`v4.35.0`) after `lake exe cache get`. Licensed under the Apache License, Version 2.0.
