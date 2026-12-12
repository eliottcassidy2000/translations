# Exact prime-power constraints hidden in residue power moments

**Problem folders:** [twin-primes](https://github.com/eliottcassidy2000/each-problem/tree/main/twin-primes) ↔ [riemann-hypotheses](https://github.com/eliottcassidy2000/each-problem/tree/main/riemann-hypotheses). In the [Prouhet stage camouflage](https://github.com/eliottcassidy2000/math/commit/3be8d1bd57b79ff35aac5616fc7b05f5d96fd86f), equal moments do not determine twin alignment. They do force concrete congruences at finer residue levels. The underlying idea that multiplicity at 1 constrains cyclotomic reads is classical; see [Borwein–Erdélyi–Kós, Theorem 2.10](https://doi.org/10.1112/S0024611599011831). Below is the prime-power residue-vector version, with a sharp ramified remainder.

Within one old residue class, index the possible sites by i=0,…,N−1. For two binary tapes, write P(T)=Σ_i u_i T^i where u_i is their signed difference. Equality of ordinary power sums through order d−1 is equivalent to (T−1)^d dividing P in Z[T], since falling factorials are a triangular basis and the divisor is monic. An affine reindexing of the old class causes no change in this equivalence.

## What the new residue marks must satisfy

For Q=p^a, put b=p^(a−1), h=(p−1)b and write d=eh+r with 0≤r<h. Let s_j=Σ_(i≡j mod Q) u_i and form the integer polynomial of degree less than h

    R(T)=Σ_(j=0)^(b−1) Σ_(k=0)^(p−2) (s_(j+kb)−s_(j+(p−1)b)) T^(j+kb).

Necessarily every coefficient of R is a multiple of p^e, and the reduction of R/p^e is divisible in F_p[T] by (T−1)^r. These two tests together are exactly equivalent to the single spectral condition P(ζ_Q)∈(ζ_Q−1)^d Z[ζ_Q]; they are not asserted to imply the original moment equality.

Indeed R is the monic remainder modulo Φ_Q(T)=1+T^b+⋯+T^((p−1)b). In the integral cyclotomic ring, p is a unit times (ζ_Q−1)^h: take the product of 1−ζ_Q^j over unit j mod Q, and each quotient by 1−ζ_Q is a unit (its norm is 1). Thus base-p division in the integral power basis removes e full layers of ramification. The remaining ring modulo p is F_p[T]/(T−1)^h, so the residual ideal is exactly the stated divisibility test.

In particular if p^e>2 ceil(N/Q), each difference of counts in R is too small to be a nonzero multiple, and Φ_Q divides P over Z. The two tapes then have the *same signed excess across all p children of any parent residue mod b*. At the first level Q=p this says all s_j are equal, hence zero because the total moment is matched. If the inequality holds at every level 1 through a, all the signed counts at level p^a vanish, by induction from the total. This yields finite residue checks distinct from the joint displacement read.

The cyclotomic valuation threshold d itself cannot be improved just from binary coefficients. Take P(T)=∏_(j=1)^d (1−T^m_j) with increasing superincreasing lengths m_j prime to p. All subset exponents are distinct, so the polynomial is a difference of two binary tapes, has multiplicity exactly d at 1, and its value at ζ_Q has (ζ_Q−1)-valuation exactly d because each factor is a uniformizer times a unit. This sharpness does not keep a prescribed small N or the other stage constraints. Even all these congruences are one-point comparisons: the placement needed for twin alignment still calls for a joint read.
