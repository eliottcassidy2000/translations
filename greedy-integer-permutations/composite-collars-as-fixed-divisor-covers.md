# Composite collars ↔ fixed-divisor covers of a progression

**Exact equivalence.** Fix a finite admissible set of core offsets H and a disjoint finite set of collar offsets C. For a progression r+Mt, all core linear forms remain admissible and every collar is eventually composite if and only if:

1. At each prime q dividing M, the chosen class r mod q is outside −H mod q.
2. For each c∈C there is a prime q dividing M with r≡−c mod q.

At q not dividing M, the affine map t↦r+Mt is a permutation, so admissibility is inherited from H. A collar with a designated q is composite for all sufficiently large t; conversely, a collar with no designated q is coprime to M and has infinitely many prime values by Dirichlet. Higher prime powers do not change either condition, so a least modulus is squarefree. This is a translation of the progression guarantee, not a claim that any such progression contains an actual all-prime core.

**Forward:** factor M and read the allowed residue and resulting subset of covered collars at each prime. **Reverse:** choose at most one allowed residue at each selected prime; CRT gives r mod the product. The minimum product corresponds to minimum total log(q) with one choice per selected prime. Forgetting which collar a prime kills can destroy feasibility even at one center.

For A203069, the least modulus is 143 for admissibility alone, or 30,030 when the entire progression is required to lie in the fixed 47 mod 210 wheel class. Each minimum has one residue class. Multi-center packing versus the cost of this cover is a separate objective. The [A203069 minimum](https://github.com/eliottcassidy2000/math/commit/496fd00e530d28b5efd35420d842b28ab5d44e4f) and the [cluster-cover calculation](https://github.com/eliottcassidy2000/abstract-structures/blob/66e22d0d895b5a5d658bf6d32b089538afda2ccc/matrix-tournament/a203069-cluster-minimum-crt-moduli.md) instantiate the same map. For the actual-prime counts, the [two extremal pattern rejection rates](https://github.com/eliottcassidy2000/math/commit/3924b64c422cc4b31167ff75ad0127c18345c11a) instead require Hardy–Littlewood to turn the singular-series ratios into frequencies.
