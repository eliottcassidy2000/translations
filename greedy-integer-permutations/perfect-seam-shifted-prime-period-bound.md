# Shifted-prime sieve shrinks the perfect XOR seam period

**Scope.** Fixed rank in the parity-crossing XOR seam on q=2^n labels. A seam is perfect when every opposite-parity repair has composite sum. This note improves the asymptotic upper bound along a subsequence; it does not change the finite 64-row or 512-row optima or assert actual adjacency in A203069.

Let L_i denote the i-fold iterated natural logarithm. For every fixed rank r there are arbitrarily large widths q with perfect natural reach

    O_r(q L_4(q)/(L_2(q) L_3(q))).

The same holds for the A203069-restricted positions, using its displacement bound as in the [original construction](https://github.com/eliottcassidy2000/math/blob/d9809576d2cb3624184602b77f817bd2a3e3ec4f/research/littlewood_a203069_perfect_seam_bandwidth_20261213.md). An independent [Chebyshev bound](https://github.com/eliottcassidy2000/abstract-structures/blob/cc25e16c780b9eb5441f62b3d5b7f7a077405be2/matrix-tournament/a203069-perfect-seam-chebyshev-period.md) gives O_r(q/L_2(q)); the gain here is the additional factor L_3(q)/L_4(q).

## The shifted-prime period

Set T(X)=lcm{p−1 : p≤X prime}. Then

    log T(X) = O(X log log X/log X).

Proof: divide prime factors of the lcm at Y=X/log X. The contribution from primes ℓ≤Y is bounded by ψ(Y) plus √X log X: prime powers above Y with base ℓ≤Y must have exponent at least two and base at most √X, and their extra contribution per base is at most log X. Thus the small side costs O(X/log X). For large X, ℓ>Y occurs only with exponent one in T(X). Any such prime factor comes from p=dℓ+1 with 1≤d≤log X. Apply the uniform upper-bound sieve for prime ℓ and prime dℓ+1 from [Luca and Pomerance, Lemma 3.1](https://math.dartmouth.edu/~carlp/rangeoflambda12.pdf#page=6), with cutoff X/d. The number of pairs for each d is O(X/(φ(d) (log X)^2)), since log(X/d) is comparable to log X. Finally `Σ_{d≤D}1/φ(d)=O(log(2D))`: expand d/φ(d) as `Σ_{b|d} μ²(b)/φ(b)` and use convergence of `Σ_b μ²(b)/(b φ(b))`. Each counted pair contributes at most log X to the lcm. This proves the bound with no lower-bound sieve or prime-tuple hypothesis.

## Translation to the seam

Use Littlewood's fixed low bit positions i and base exponent h₀ (depending only on r). For K=2^k choose odd prime divisors of the fixed seed values (2t+1)2^h₀+1+Σδ_i2^i, 0≤t<K, δ_i∈{−1,0,1}; h₀ can ensure all these odd values exceed one. They are at most X=C_r K. Rather than multiply local periods, take h≡h₀ modulo T(X). Fermat's little theorem preserves every chosen divisor because ord_p(2) divides p−1. Take h the first such exponent above a threshold O_r(log K) ensuring every target sum strictly exceeds X. Then h≤T(X)+O_r(log K), and all repair sums in question have a proper divisor. Equivalently, the r generators are 2^h−1 and the r−1 low bit masks, on the width q=K2^h. The largest XOR difference is at most 2^h−1, so the natural reach is at most q/K. Positional reach changes by at most 16.

Now U=L_2(q)=log log q≤C_r K log log K/log K. Rearranging gives 1/K=O_r(log log U/(U log U)), as stated. For example, if K≥U² the conclusion is immediate; otherwise for large U the displayed inequality also forces K≥c_r U, so log K and log U are comparable. The widths tend to infinity because K does. For each fixed K, all sufficiently large h in the chosen congruence class work: their exponent density is at least 1/T(C_r K), hence at least exp(−O_r(K log log K/log K)). This is a lower density in the exponents n, not in all integer widths, and optimality of the period bound for this specific seed is not claimed.