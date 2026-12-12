# One-sided GRH tests on logarithmically thinned prime ranks

[Source docket](https://github.com/eliottcassidy2000/each-problem/tree/main/riemann-hypotheses) · [Proof on math main](https://github.com/eliottcassidy2000/math/blob/27a9ab5e728b007809d389e8a6fc63d0faf7f364/research/grh_log_thinned_identity_prime_rank_knots_20261212.md)

Combine the [identity-class lower read](one-sided-identity-prime-knot.md) with [rank sampling](square-rank-prime-knots.md), using Chebyshev's upper bound on the total prime count to save logarithms. For each fixed modulus q, use **only** the primes P≡1 mod q whose rank in that class is floor(j²(log(j+1))³). The lower bound θ₁(P)−P/φ(q) ≥ −O_q(√P log²(2P)) on these samples is already equivalent to Dirichlet GRH for that modulus, including ζ. There are O(√X/log² X) samples through height X.

**Why the omitted values cannot hurt.** Bound the positive mass that can arrive before the next sample by the rank gap times log P. Since rank≤O(P/log P), that makes the skipped mass O(√P log² P). The envelope P/φ(q)−C√P log²(2P) is increasing eventually, so the next sampled lower bound controls the intervening heights without any prime-gap hypothesis. For a signed zero-baseline exact-conductor score, sample only positive-weight arrivals; use the unconditional fixed-modulus prime number theorem to compare neighboring sampled heights. This is a one-way interpolation of bounds, not recovery of the skipped exact trajectory.

**Fixed clipped form.** If using the signed regular-tournament read with cap ceil(√P log³(2P)), ranks floor(j²(log(j+1))⁵) suffice for its eventual lower-nonsaturation test. There are O(√X/log³ X) samples, and large positive overflow is irrelevant.

The same positive-baseline interpolation applies to bounded nonnegative prime weights such as the [Frobenius-coloring test for a normal closure](https://github.com/eliottcassidy2000/math/blob/1c5986de470592950b8f70a978c6b52fd6e3d167/research/dedekind_rh_one_sided_frobenius_coloring_knots.md). It reduces the samples, not the work of deriving the arithmetic lower bound at those samples.
