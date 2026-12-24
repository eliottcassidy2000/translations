# Affine split refinements ↔ binary partitions ↔ absolute zeta ambiguity

[Exact proof S6117](https://github.com/eliottcassidy2000/each-problem/commit/9c3808e77c478e939c9558732ff5be34a2a0ab68).

The one-gap positive strip with g spacers has original count polynomial 1+q^g. Refine its nonempty affine cell by replacing A^j with two A^(j−1) cells, preserving its F2 points by first-coordinate labeling. The pinned empty point stays. This operation's obtainable polynomials are exactly 1+Σc_j q^j with c_j nonnegative integers and Σc_j2^j=2^g, by descending split allocation. Binary partitions are therefore a reversible parametrization of the count-polynomial images, not of the labeled sequences of refinement edits.

For any finite fixed Q containing 2, split positive/negative coefficients of ∏_{q∈Q}(x−q). Add equal filler points to embed the pair in 2^g. The resulting two actual split models agree at each field size in Q, but differ at 1. Include x−1 in the kernel polynomial to preserve F(1) as well while differing in full absolute zeta. Counting partitions gives 2^(g²/2−O(g log g)) possible distinct absolute zetas in a single joint observation fiber even when F(1) is supplied. No field extension compatibility inferred from this finite data.

All field extensions of a single fixed q>1 suffice to identify the finite count polynomial (infinitely many roots of the difference force zero). A sufficiently large height-dependent q also separates via digit expansion. These are exact statements about polynomial data; neither implies an actual absolute shtuka category, comparison theorem, or global slope inequality. The native strip and its ordinary path count only fix the binary specialization.
