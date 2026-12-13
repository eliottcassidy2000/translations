# A203069 offsets → prime-pair counts with a controlled remainder

See [greedy sparse veto and local order](./a203069-sparse-veto-and-local-order.md) and the [twin primes problem](https://github.com/eliottcassidy2000/each-problem/tree/main/twin-primes).

An isolated prime causes a (+2,−2) pulse in the displacement record. When the separation is 2, 4, or 6, the two pulses interact. Only an isolated pair at gap 2 generates a +4 displacement. A fixed-shift three-prime sieve makes clusters of three or more contribute O(N/log³N), so the number of +4 displacements through index N is π₂(2N)+O(N/log³N). In the same characteristic, twice the number of displaced positions minus the number of non-+1 jumps is 6π₄(2N)+O(N/log³N).

This is an unconditional translation of a statistic at second order, not a proof of infinitude of twin or cousin primes. The error term can dominate if those pairs are very sparse. Compared with [one-point GRH repair](../dirichlet-grh/marked-edit-distance-and-twin-prime-gap.md), these observables retain close arrivals rather than merely the class totals. For the fixed-shift upper-bound sieve see [Ford–Konyagin–Luca, Lemma 5.1](https://www.ford126.web.illinois.edu/wwwpapers/chains.pdf#page=12).

[Proof, local tables, and the separate 64-row cross-cut filter](https://github.com/eliottcassidy2000/math/blob/2a45b8bf202dae3ef470e19d6a3de5f652b45e6d/05-knowledge/results/fermat_a203069_prime_pair_correction_and_64_seam_cross_filter_20261213.md)
