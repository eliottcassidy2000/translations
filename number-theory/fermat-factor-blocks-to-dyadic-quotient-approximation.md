# Deep Fermat factor blocks → dyadic quotient approximation

Carrier: a marked k-block factorization of 2^M+1; keep the common depth r, B=2^r, each block 1+a_iB, and d=M−(k+1)r. In the range 0≤d<r, exact division yields Q_i(1+a_iB)=a_i^(k+1)+(−1)^(k+1)2^d. With the integer quotient retained this identity is equivalent to that block dividing 2^M+1; multiply by the inverse of a_i modulo 1+a_iB for the reverse implication. An individual block need not extend to the specified multi-block factorization. The congruence a_i^(k+1)≡Q_i mod 2^d forgets divisibility and does not imply a factor.

Global product height forces a smaller block at the common-depth boundary to have a_i of order B^(1/k) and Q_i bounded. Compactness fixes a 2-adic root along a subsequence; the Subspace Theorem then excludes unbounded r on each fixed-width strip for k≥3. Neither the congruence nor the resulting exclusion supplies a proper divisor.

[Proof and finite three-block refinement](https://github.com/eliottcassidy2000/math/blob/f269760db473b7b86fad1edb769ba7021eb509a5/research/heraclitus-fermat-multiple-deep-factors-bounded-fringe.md).
