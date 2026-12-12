# A5 Dedekind RH ↔ a sparse Petersen dart tournament test

[Proof and sharp density](https://github.com/eliottcassidy2000/math/blob/3c4aa5df7b4eb3c6a9a0f3ca061727e841e034d0/research/dedekind_a5_petersen_dart_sparse_prime_knots.md)

Start with the Petersen graph as disjointness of duads on five labels. At each unramified prime choose the Frobenius permutation, and use one triple of tournament vertices per directed Petersen edge. The triple is cyclic precisely when Frobenius fixes that directed edge. Orient all arcs between triples forward in one fixed block order. The triangle count is independent of that order and equals the fixed-dart count: 30 on split primes, 2 on double-transposition primes, 0 otherwise. The exact test is a single eventual lower bound for the Chebyshev sum of these counts times log p, with main term P and square-root times log-squared error, checked only at positive-weight primes. It is equivalent to RH for the A5 closure.

The arithmetic certificate is the positive equality ζ_(L^C2)^3 = ζ_L ζ_(L^V4)^2, induced from the three order-two lines inside a Klein group. No Artin holomorphy is assumed. Positive primes have density 4/15, optimal among nonempty proper-coset positive registers. The 30 darts are label cost; the displayed unmarked triangle construction uses 90 vertices and does not assert optimal vertex cost. The lower bound remains open.

Compare [the 17-label sparse read](https://github.com/eliottcassidy2000/translations/commit/8647b150aa5ca3283f0d10030675ea59dc87f1e5) if using fewer labels rather than fewer prime knots.
