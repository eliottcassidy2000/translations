# Elementary abelian line partitions give exact relative zeta tests

The [projective Klein-four prime test](https://github.com/eliottcassidy2000/math/commit/dfaf1270104c7efde7c38c4daa11bad808a69671) has a group-independent source. Let L/Q be Galois with group G of order N. Suppose E≤G is elementary abelian of order p^r, r≥2, and all its order-p subgroups are conjugate in G. Choose one such line C, and set A=L^C and B=L^E. Write m=(p^r−1)/(p−1), the number of lines, and a=(p^(r−1)−1)/(p−1). Then
```
ζ_A^m = ζ_L^a ζ_B^(m−a),
(ζ_A/ζ_B)^m = (ζ_L/ζ_B)^a.
```
In particular a positive prime-knot register from the proper coset orbit G/C tests full Dedekind RH for L, and the smaller quotient ζ_A/ζ_B tests exactly the off-line zero set of ζ_L/ζ_B. For r=2 these formulas include the three-line Klein identity.

## Proof by counting lines before induction

Within E, for each line C_i, the character of the E/C_i action reads p^(r−1) at the identity and on nonzero points of C_i, and zero elsewhere. Every nonidentity element of E lies on a unique line. Therefore the sum of the m line characters is a·reg_E+(m−a)·1_E: on a nonidentity element the right side is p^(r−1), and at identity it is m p^(r−1). Induce to G. Conjugacy fuses all the terms on the left into m copies of one proper coset action. Artin formalism for permutation actions yields both identities. Since A/B and L/B are Galois, both relative quotients are entire by Aramata–Brauer, so there is no cancellation ambiguity in the relative identity.

## Relative prime support is still only identity and line classes

The first-power prime weight of ζ_A/ζ_B is
```
χ_(G/C)−χ_(G/E) = (a/m)(reg_G−χ_(G/E)).
```
It is positive at identity, negative on every nonidentity class meeting E, and zero elsewhere. Its mean is zero. Thus the one-sided lower test can be checked at completely split primes, even though the full positive G/C test also checks every prime whose class meets a line. The same Mellin and Chebotarev argument as in the [signed A₅ split-knot translation](./a5-relative-single-negative-class.md) applies, since the quotient is entire and the main pole has canceled. The ordinary positive G/C test instead has a linear main term and is equivalent to absolute Dedekind RH by the first factor identity and the Galois descent from L. This makes the role of the 3+1 pattern precise: it is a partition of nonidentity elements into marked cyclic directions, not a claim that a mere count of subgroups proves a prime inequality.
