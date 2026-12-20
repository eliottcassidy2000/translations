# Marked Newton face ↔ a numerical semigroup of return lengths

[Proof and exact examples](https://github.com/eliottcassidy2000/math/blob/2a7751b6872b286e7af89351615ca4d75a5ee073/research/heraclitus-bsd-staircase-edge-period-conductor.md). This extends [the odd-power character test](https://github.com/eliottcassidy2000/abstract-structures/blob/b4873fd94c0b88d8b613548885ca73de20862a82/abstract-concepts/bsd-staircase-odd-power-parity-character.md).

**Exact map.** On an exposed face through the corner, subtract the corner from each allowed mark. Hitting the corner at power K is equivalent to a zero-sum multiset of exactly K translated marks. Differences generate a sublattice; the common mark class in the quotient gives the eventual period. On a primitive integer edge it is the gcd of pairwise step differences.

**What the residue forgets.** Even period one does not price the finite wait. Minimal zero-sum relations on the edge have length at most the span A+B. From their normalized lengths form a residue graph modulo the shortest return a. Its shortest representatives are exactly the Apéry set and bound the conductor by (a−1)(floor((A+B)/h)−1), where h is the period.

**Worked boundary.** Three marked steps −1,m,m+1 correspond to generators m+1,m+2 of the return-length semigroup. The period is one but the last missing length is m(m+1)−1, attaining the bound. This is an exact test of the exponent support in an auxiliary polynomial power, not whether the coefficient vanishes at that support, and not the arithmetic transfer.
