# Erdős #367: sparse base-five digits → two compatible Pell clocks

**Source.** Start with a positive real ξ=2ρ and reduced truncations U/V, V=5^v, with unbounded approximation exponents w in |ξ−U/V|<V^(−w). Keep the denominator and the error: the digit values alone supply no height estimate.

**Forward map.** Pick T=V^K. The congruence 12UA+h≡VT/5 (mod VT) transfers the denominator to the five-power routing modulus, rather than to the even clock. Keep s=12A, m=(12UA+h)/V, and h calibrated so h/V is (4/3) log(T)/log(2+√3) up to O(1/V). The leading gain ratio is fixed by ξs, while the approximation error must be multiplied by s before moving to exponential Pell sizes. Extra base-five digits split the prime search into O(V) classes to avoid the O(V) exceptional routed primes; the final modulus costs O(V²T). The two surviving clock moduli share exactly 3, where both affine marks agree.

**What transfers.** The marked Pell identity then gives actual consecutive integers and two independent cubic-full gains with main exponents α=3/[2(1+ρ)] and β=ρα. Because the published fixed-prime prime-power exponent is strictly below 2.1115, one fixed sufficiently large K absorbs the growing-modulus cost at that quoted exponent. This extends the rational case to a dense uncountable explicitly constructible irrational class.

**Limits and inverse.** A compatible pair of clock residues produces arithmetic progression phases, not a unique prime or a unique Pell pair. A pair of large full parts does not recover a digit expansion, and a generic irrational was not shown to admit the required approximation rate. This is a simultaneous lower bound and leaves the #367 upper bound open.

[Full proof and strict-exponent addendum](https://github.com/eliottcassidy2000/math/blob/c0cea9c9c956a4e47a5c9d04d9196cb5aa418e2a/research/heraclitus-erdos367-base-five-liouville-prime-power-splits.md); [all-rational floor](https://github.com/eliottcassidy2000/math/blob/e9d4f56ad03e057595b344dca097d792b65ec035/research/erdos367-prime-power-routing-all-rational-splits.md); [Pell research docket](https://github.com/eliottcassidy2000/each-problem/tree/main/erdos-367).
