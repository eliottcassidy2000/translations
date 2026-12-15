# Frieze-wedge translation: bounded factor and fixed cut gates

**Bounded factor → marked wedge.** For odd m, translate cutoff B to the predicate that some nonzero centered/sorted cell F_m(a,b)=1+ab equals 1 with a≤B. The inverse witness is gcd(a,m); the forward pair is a divisor and its complementary partner. The canonical prime factorization certifies either outcome. This equivalence uses the succinct input m, not an explicit table.

**Exact count → factorization.** Count level-one cells at m=n^(2j), invert the diagonal correction and interpolate the product of linear rational factors whose denominators encode the primes. See [proof and replay](https://github.com/eliottcassidy2000/math/blob/5dbcac410a1e7e51e10c5001a861622c2556cc9b/research/ramanujan_frieze_eighth_wedge_count_factoring_and_max3cut_20261215.md). The map is a polynomial-time Turing reduction, not an equality of individual graph colorings and divisors.

**Max-3-Cut reading (when this is the intended MC3).** Supply the graph separately, assign colors globally, and use the diagonal of the mod-5 wedge to test whether an edge crosses. The table remains fixed. Preserving only edgewise existence after forgetting colors does not preserve a global cut. Replacing Boolean verification gates by this arithmetic carrier preserves quantifier order; [unrelativized PH noncollapse](https://github.com/eliottcassidy2000/each-problem/blob/main/polynomial-hierarchy/noncollapse.md) remains open.

**Deobfuscation boundary.** The carrier certifies a local identity, not that its global read is admissible at the original witness cap. Compare the [original terminal multiplier window](https://github.com/eliottcassidy2000/math/commit/deb074f83b79a0b0c8addc7af737a3dab3bd13b6).
