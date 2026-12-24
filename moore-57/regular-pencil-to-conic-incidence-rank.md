# Local spread pencil → incidence kernel → integral support

Source [S6127](https://github.com/eliottcassidy2000/each-problem/commit/3595ad61ca77c58f06f08daa31a8a06b4a0a0844), and [Wu 2010 Theorem 1.3(iv)](https://arxiv.org/pdf/1002.1138).

Given f:F_p²→F_p² with all y+t f(y) permutations, retain the individual multiplicities n_v. For every affine slope line L, N_L=Σ n_v is divisible by p. Sum the p fiber tests of the projected permutation along a+t s to see exactly N_L/p points in each source line. Distinct slope colors on L cannot coexist on one such source line, else a unique t gives a collision. So N_L/p divides each n_v in L.

For a normalized Desarguesian pencil, legal regular directions are internal conic points a²+bc nonsquare. Extend the measure by zero on the infinity line. The projective incidence matrix on internal points has full column rank p(p−1)/2 over F_p (Wu), hence all n_v divisible by p. A proper slope line containing ≥2 used directions has N_L/p in 1,…,p−1; its integer tariff divides each reduced n_v/p, which cannot sum to the tariff. Thus support collinear. This last step uses primality, not just prime characteristic.

The transfer preserves line addresses and physical source occupancy. It forgets the exact internal permutation only AFTER the two independent constraints are proved. A prime-power extension cannot simply reuse this proof. For PG(3,7), the archived adjacent plane-slice exclusion completes restricted nonexistence, leaving irregular and other models open. The mixed model needs at least 50 irregular spreads.
