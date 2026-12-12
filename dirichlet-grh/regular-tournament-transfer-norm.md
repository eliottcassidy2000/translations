# Dirichlet GRH → a norm test on a bank of regular tournaments

**Status: exact equivalence at fixed modulus, not a proof.**  
**Source problem:** [each-problem/riemann-hypotheses](https://github.com/eliottcassidy2000/each-problem/tree/main/riemann-hypotheses).  
**Shared finite representation:** [each-problem/absolute-shtuka](https://github.com/eliottcassidy2000/each-problem/tree/main/absolute-shtuka), specifically its marked matrix seams. This is a common construction, not a reduction to the absolute-shtuka conjecture.

For G=(Z/qZ)^×, stamp each residue multiplication a on a bank of ordinary regular tournaments with 4|G|+1 vertices. Mark left and right paired ports. The normalized difference from a single reference board has left-to-right block P_a, which sends f(g) to f(ag). The pair-constant directions disappear. This retains even-order steps without asking them to be automorphisms of any tournament.

Weight the differences by prime-power masses in their residual classes, minus X/|G| each. Call the resulting real skew matrix K_q(X). The left-to-right block B simultaneously diagonalizes at all Dirichlet characters. Its chi eigenvalue is psi(X,chi) minus X for the principal character, and psi(X,chi) otherwise. Therefore Dirichlet GRH (including ordinary RH) is exactly the claim that, at every fixed q, for each epsilon>0 the operator norm of K_q(X) is O_q,epsilon(X^(1/2+epsilon)). The norm bound is equivalently positivity of tI+iK_q(X) at that threshold. The principal mode tests ordinary RH, and projecting it out leaves precisely the nonprincipal tests.

**Inverse and losses:** The identity row of B recovers the labelled prime residue ledger exactly after adding back X/|G|. The singular values alone keep magnitudes, not phases or the labels of characters. Unaligned unlabeled boards do not retain the inverse. Centering by the observed average, rather than X/|G|, loses the principal test. The remaining task is a cancellation theorem for the actual prime coefficients, not a property guaranteed by ordinary degree balance.

**Companion representation:** [triangle circulation](triangle-circulation.md) reads the centered residue energy. Applied to the same coefficient vector c, the cross block has squared Frobenius norm |G| times sum c_a², by the disjoint permutation supports. The operator norm reformulation instead puts the largest character error on view. Comparing the two norms costs at most sqrt(|G|), harmless for equivalence at fixed q but not for uniform-in-q estimates.

[Full proof and archive connections](https://github.com/eliottcassidy2000/math/blob/209f213d7b38fa84e2d802afd6bc0b72ea243f3f/05-knowledge/results/ramanujan_dirichlet_grh_regular_tournament_translation_20261212.md). Exact integer checks: 649 regular templates, 370,417 marked block entries.
