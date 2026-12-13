# Greedy permutation ↔ tested odd-sum statuses

**Exact inverse on the image.** From A203069, recover every prime rejection and composite acceptance by listing the still-unused opposite-parity candidates through the chosen one. In the other direction, filling the unqueried input bits arbitrarily produces the identical walk when all tested bits are retained.

**Exact loss.** In a synchronized abstract feed with an isolated blocker p, the bit at p+6 is never examined. Both completions give the same entire permutation. This is not a claim that actual primality can be varied. In the real walk, 53 is the first missed odd prime; width eight makes a finite prefix sufficient to certify that no later query sees 53.

**Number-theory output.** The pair-gap-six term and its three triple corrections give the missed-prime counting function up to O(Y/log⁴Y) by an unconditional fixed-tuple upper-bound sieve. The [proof and tests](https://github.com/eliottcassidy2000/math/blob/847a7d68f4891368e42f3d7f8a8a7eea814aca96/05-knowledge/results/ramanujan_a203069_prime_query_blind_spot_20261213.md) distinguish this read from [displacement and twin-count statistics](two-prime-clusters-and-twin-prime-counts.md).
