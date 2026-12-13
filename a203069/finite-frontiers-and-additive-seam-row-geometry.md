# A203069 and additive seams: two kinds of exact locality

**Sources:** [A203069](https://oeis.org/A203069) and the [64-row additive tournament seam](https://github.com/eliottcassidy2000/math/blob/3898b6f47885986a2c1e98fbb0c2fdb3612c9b90/research/littlewood_additive_seam_exact_64_by_anchored_groups_20261213.md).

| Register | Exact local question | What the proof needs |
|---|---|---|
| Alternating greedy positive ranks | Can an unchosen rank lag forever, or can the next rank run away? | A uniform upper density below 1/3 for forbidden entries in every short interval, not just low overall density. A prime-divisor wheel supplies it. |
| Optimal seam rows on named binary addresses | How many rows may stay unchanged when its three-space changes? | Directions in the symmetric difference give a rook-conflict graph on two quotient shores. A maximum rook packing bounds the unchanged rows; explicit covectors attain it. |

[Analytic greedy-frontier proof](https://github.com/eliottcassidy2000/math/blob/012d55e1e20d700eb73c9103a9bca5559b2836ba/research/a203069_analytic_frontier_and_additive_seam_29_row_barrier_20261213.md) · [Sharp finite-state proof for 8 and 11](https://github.com/eliottcassidy2000/math/commit/d8dd131d0782519de8222ce4be5daaf051701f2d) · [Exact seam distance 32, 48, 56](https://github.com/eliottcassidy2000/math/blob/1a2d8998570fd9042eb2e9c37d962d6ebf9dcfa3/research/optimal_additive_seam_row_distance_grassmann_20261213.md)

**Transfer:** record which local slots are available and count conflicts in that register before passing to global counts. **Not an equivalence:** the greedy sums have no binary Grassmann coordinate, and the prime sieve does not prove the 224 seam optimum. The rook graph is an exact translation of the necessary no-conflict condition for unchanged rows; attainment additionally needs a compatible family of covectors.
