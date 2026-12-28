# Green's Open Problem 76 — Subset $C \log \log n$ Net for Axis-Parallel Rectangles

## Overview & Original Problem
Ben Green's Open Problem 76 asks about the smallest threshold $k$ (as a function of $n = |A|$) such that every finite set $A \subset \mathbb{R}^2$ of $n$ points admits a subset $A' \subseteq A$ of size $|A'| \le n/2$ (a half-size subset net, or equivalently a 2-coloring in which no $k$-rich rectangle is monochromatic on one side) that hits every axis-parallel rectangle containing at least $k$ points of $A$. While the existence of a universal constant $k$ was disproved by Chen, Pach, Szegedy, and Tardos (2009), Aronov, Ezra, and Sharir (2010, Theorem 2.2) showed that $k = O(\log \log n)$ suffices.

This repository formalizes the unconditional $O(\log \log n)$ upper bound `Green76.green_76.variants.subset_log_log` in Lean 4 with explicit constant $C = 1000$.

## Formalized Statement(s)
Target declaration(s) adapted verbatim from [`google-deepmind/formal-conjectures`](https://github.com/google-deepmind/formal-conjectures/blob/017f9f77ee753c7a00de0171c9f73a19832b4e89/FormalConjectures/GreensOpenProblems/76.lean) (commit `017f9f77ee753c7a00de0171c9f73a19832b4e89`):
- `Green76.green_76.variants.subset_log_log`

- **Scope**: Complete formal proof of the variant `Green76.green_76.variants.subset_log_log` (with explicit witness `C = 1000`).
- **Conditionality**: Unconditional (standard Lean 4 axioms only: `propext`, `Classical.choice`, `Quot.sound`).

## Mathematical Sources & Existing Formalizations
- **Original Proof**: Boris Aronov, Esther Ezra, and Micha Sharir, *Small-size $\varepsilon$-nets for axis-parallel rectangles and boxes*, SIAM Journal on Computing 39.7 (2010), 3248–3282, DOI: `10.1137/090762968`, Theorem 2.2.
- **Problem Statement**: Ben Green, *100 open problems* (2024), Problem 76.
- **Upstream Statement**: `google-deepmind/formal-conjectures`, `FormalConjectures/GreensOpenProblems/76.lean` (commit `017f9f77ee753c7a00de0171c9f73a19832b4e89`).
- **Existing Lean Formalizations**: None known for `Green76.green_76.variants.subset_log_log` at commit `017f9f77ee753c7a00de0171c9f73a19832b4e89`.

## Proof Strategy
`Solution.lean` implements a self-contained four-stage combinatorial and probabilistic proof (with explicit constant `C = 1000`):

1. **Grid / Permutation Reduction (`exists_grid_reduction`)**: Any finite point set $A \subset \mathbb{R}^2$ of size $n$ is mapped via lexicographic `Finset.orderIsoOfFin` on $(x, y)$ and $(y, x)$ to a permutation $\pi \in S_n$ so that hitting $k$-rich grid rectangles for $\pi$ pulls back to `HitsRichRectangles k A A'` without assuming general position.
2. **Dyadic Bit-Split Decomposition (`exists_dyadic_split`, `prefixSet`, `gapSet`)**: With $D = \lceil \log_2 n \rceil$, any grid rectangle containing at least $2k_1$ points splits along the highest differing bit $d < D$ of its minimum and maximum $x$-coordinates into a left and right dyadic slab, at least one of which contains $\ge k_1$ points; anchoring at its extreme $x$-point $p$ places all of them inside `gapSet π (prefixSet d p) S p`.
3. **Exact Finite Uniform Probability Bound (`card_avoid_subset`, `card_gap_ge_le`)**: Over the finite probability space $\omega : \operatorname{Fin} n \to \operatorname{Fin} 4$ (sampling $S(\omega) = \{i : \omega(i) = 0\}$ with marginal $1/4$), the event $\#\mathrm{gapSet}(\omega) \ge k_1$ forces $\omega$ to avoid one of $k_1$ fixed $k_1$-element sets formed by $p$, the first $r$ elements above $\pi(p)$ in $P$, and the last $k_1 - 1 - r$ elements below $\pi(p)$ in $P$. Using `Fintype.piFinset`, each fixed $T$ has exact avoidance count $3^{|T|} 4^{n - |T|}$, yielding $\#\{\omega \mid k_1 \le \#\mathrm{gapSet}(\omega)\} \le k_1 \cdot 3^{k_1} 4^{n - k_1}$.
4. **Repair Union, Averaging, and Explicit Analytic Bound (`hitsRichGridRects_union_repair`, `exists_grid_net_of_prob_bound`, `prob_bound_for_C1000`)**: Adding all bad anchor points $S_{\mathrm{rep}}(\omega)$ guarantees hitting every $(2k_1)$-rich rectangle. For $C = 1000$ and $k = \lceil C \log \log n \rceil \le n$, elementary bounds via `Real.exp_bound` give $D \cdot k_1 \cdot (3/4)^{k_1} \le 1/4$, so $\mathbb{E}[|S(\omega) \cup S_{\mathrm{rep}}(\omega)|] \le n/2$, and averaging produces a deterministic $\omega$ with $|S(\omega) \cup S_{\mathrm{rep}}(\omega)| \le \lfloor n/2 \rfloor$. When $n < k$, the empty set vacuously suffices.

## Reproduction
- **Lean toolchain**: `leanprover/lean4:v4.36.0`
- **Mathlib revision**: `fc4f59e577feb1a4956671bc04ac18aaaf8cd842`

```bash
lake build Challenge Solution
```

## Attribution & AI Disclosure
Hong Haomiao (@dumbjack) directed the project, established the research selection criteria and maintains the repository. Gemini Neon generated and refined the Lean formalization. The proof was mechanically checked using Lean 4 and Mathlib. No independent human review of the mathematical proof is claimed.

## License
Apache-2.0 (see `LICENSE`).
