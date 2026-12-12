# A Dedekind RH register with no split-prime arrivals

The [A₅ signed coefficient region](https://github.com/eliottcassidy2000/math/commit/9ecc610a821c2b32d4c98cb042af12bb182f3cf6) permits split weight zero if all three nonsplit classes are retained. There is a direct reason that works for every finite nontrivial Galois extension L/Q, not just A₅. Write n=[L:Q], and let θ_ns(X) sum log p over unramified primes p≤X that do **not** split completely. Conditional on ordinary RH for ζ, Dedekind RH for ζ_L is equivalent to the eventual **upper** bound
```
θ_ns(P) ≤ (1−1/n)P + C_L sqrt(P) log²(2P)
```
at nonsplit primes P only. No split primes are summed or used as knots in this register. Pairing it with the separate [ordinary ζ knot test](./prime-knot-and-midpoint-register.md) gives an unconditional equivalence, not a proof of either inequality.

## Why deleting split arrivals is safe with the principal mode supplied

At unramified primes the permutation character of the regular action is n at split primes and zero otherwise. Therefore the quotient
```
Q(s)=ζ_L(s)/ζ(s)^n
```
has first-power log-derivative weights zero at split primes and −n at every nonsplit prime. Higher powers and finitely many ramified local factors give holomorphic corrections on Re(s)>1/2. Under ordinary RH, Q has no poles there away from s=1; its off-line zero orders are exactly those of ζ_L. The pole at 1 becomes a zero of order n−1, accounting for the *negative* main term −(n−1)X of its log-derivative sum. This argument invokes no Artin holomorphy.

The negative of the centered upper test is an eventual lower bound for the quotient's prime sum. It propagates from the previous nonsplit prime to any intervening real point: the raw nonsplit sum remains constant while (1−1/n)X plus its error majorant is increasing. Landau's one-sided Mellin argument now excludes every possible off-line zero of Q, because every real singularity to the right of 1/2 would have negative residue after removing the main term, incompatible with the Mellin transform of the eventually nonnegative majorized error. Conversely Dedekind RH yields the asserted estimate by subtracting the fixed-field and rational prime counts from their explicit formulae.

## Tournament representation

Any faithful G-set has a one-bit simultaneous consistency test: is every labeled point fixed by this Frobenius? Orient a three-vertex block cyclic exactly when the answer is no. This uses such a block at every nonsplit prime and none at split primes, so θ_ns is the sum of log-weighted triangle counts. The logical test is an AND of individual fixed-label checks before complementing it, not a sum of fixed-point counts. Thus this route makes the triangle register tiny but its arithmetic support dense (density 1−1/n). It complements, rather than dominates, the positive split-only test, which samples density 1/n and checks the opposite one-sided inequality.
