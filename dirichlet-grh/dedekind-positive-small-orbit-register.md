# Dedekind RH with smaller positive Frobenius registers

The [Frobenius coloring knot test](https://github.com/eliottcassidy2000/math/commit/1c5986de470592950b8f70a978c6b52fd6e3d167) puts a free orbit into the marked G-set. That is sufficient but not necessary. You can use only smaller orbits when their intermediate-field characters together account for the regular character.

Let L/Q be Galois with group G. Use a finite nonempty multiset of subgroups H_i and at good primes put weight w(p)=Σ_i #Fix(Frob_p on G/H_i). Then the one-sided weighted prime-knot inequality in the cited note (baseline equal to the number of summands) is equivalent to RH for the product Z(s)=∏_i ζ_(L^H_i)(s), using its positive factors and the same Landau argument. If the regular character belongs to the rational span of these permutation characters and the trivial character, and ζ itself is one of the tested factors **or** is separately known to satisfy RH, this already gives RH for L. Indeed clear denominators in the character identity and use the permutation Euler-product identities to express ζ_L^d as a quotient of integral powers of the tested zeta functions and ζ. Every factor is nonvanishing and holomorphic on Re(s)>1/2 away from s=1, so neither negative powers nor tame/ramified places create a zero there. One can also allow dropping the finitely many ramified Euler factors at every step, since they are nonzero and holomorphic on Re(s)>0. Conversely RH for ζ_L gives RH for every intermediate field by Aramata–Brauer.

## The S₃ example needs no free orbit and no extra ζ read

Let F be a non-Galois cubic, K the quadratic resolvent, and L the normal closure. Use the disjoint union of the three embeddings of F and the two embeddings of K. The three Frobenius weights at splitting types (111),(21),(3) are
```
5, 1, 2,
```
with baseline 2P, compared with the weight triples (27,9,3) or (9,1,0) in the earlier constructions. A single one-sided inequality with these weights is equivalent to RH for ζ_L.

To verify the missing ζ factor, note that ζ_K/ζ is entire (quadratic Dirichlet L-function, or Aramata–Brauer). So testing ζ_K already excludes zeros of ζ to the right of 1/2. In permutation characters,
```
χ_reg = 2χ_(G/C₂) + χ_(G/C₃) − 2·1.
```
Check on the three conjugacy classes: (6,0,0) = 2(3,1,0)+(2,0,2)−2(1,1,1). Thus ζ_L=ζ_F²ζ_K/ζ² up to finitely many Euler factors, with no need to assume Artin holomorphy. The positive arrival stream uses one root-mark view and one parity-of-permutation view; it does not use a joint pair of roots. The price is that it reads all good primes, whereas the ordered-pair read can omit those without a linear factor.

Among permutation registers using only proper orbits of S₃ of size 1,2,3, total degree five is minimal for the rational-span criterion: the sign coordinate needs a two-point orbit and the standard coordinate a three-point orbit. Repeating either alone cannot replace the other. This is a cost minimum for the stated character criterion, not a lower bound on every possible analytic proof of RH for L.

For other groups this suggests a finite optimization: choose a small collection of subgroup orbit types, checking their permutation characters via named cycle marks, before trying to prove the resulting one-sided prime inequality. The arithmetic challenge remains proving that inequality.
