# Square-rank sampling for the marked-edit GRH test

**Source representations:** [marked edit distance](./marked-edit-distance-and-twin-prime-gap.md) and [prime knots for integrated residue energy](./prime-knot-and-midpoint-register.md).

**Exact transfer.** Let p_n be the nth prime. In the unsmoothed edit formulation it suffices to test p_(j²), rather than all x or all primes. An arrival changes the marked edit distance by at most two: a balanced integer target extends by filling a smallest class, and can be restricted by removing from a largest class. Between these checkpoints the error in passing from the two endpoint principal counts to any interior point is at most the number of arrivals, by monotonicity of both π and Li. The gaps in prime **rank** are 2j+1, so this inflation preserves the fixed-modulus square-root scale with no extra assumption on gaps in prime **value**.

**Failure test.** In the two-class model, a checkpoint gap of g arrivals permits maximum intermediate excess (g+|A+B|)/2 with endpoints A,B. Two deterministic streams can agree at all sampled ranks, with the same total mass accuracy and even the same sampled heights, yet one can hide peaks of almost g/2. Predetermined schedules with a smaller power than √rank cannot give a square-root guarantee by interpolation alone.

**What remains.** The sampling count is smaller, not the proof burden at the sampled primes. This does not give a sublinear-time way to find those primes or a restriction on arithmetic proofs using more than the sampled counts.

[Proof and exact endpoint replay](https://github.com/eliottcassidy2000/math/blob/7e4bcbbd1efc6bc0d0459b03bac6f1868b0a5442/05-knowledge/results/fermat_dirichlet_grh_square_prime_ranks_and_sampling_barrier_20261212.md)
