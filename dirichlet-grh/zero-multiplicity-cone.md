# Sparse Frobenius registers as an exact zero-multiplicity cone

The [A₅ frontier](https://github.com/eliottcassidy2000/math/commit/3286aa80af90ef5492f03864c2b8690f4906def9) separates the size of a marked register from the density of prime knots it needs. Its proof mechanisms can be compiled into one finite test for any fixed finite Galois group. This is an implication checker within a specified arithmetic model, not a proof of the prime inequalities.

Index the variables m_H by subgroup conjugacy classes. At a putative off-line zero, these are the nonnegative integer multiplicities in ζ_(L^H); the target is m_1, the normal-closure multiplicity. Make a matrix C whose H column is the permutation character of G/H. Then:

* every rational relation in ker(C) gives an equality among the m_H, by Artin formalism for permutation characters;
* each normal inclusion H≤K gives m_H≥m_K, by Aramata–Brauer;
* every one-sided knot test already shown to exclude zeros and poles of its meromorphic quotient supplies a linear equation b·m=0. For a positive product this encodes each observed zero-free factor as well, by nonnegativity.

Form the real polyhedral cone of these equalities and inequalities. The observed registers force m_1=0 by this proof system **iff** that cone has no element with m_1=1. The forward direction is immediate. For the converse inside the model, a nonnegative rational feasible point exists whenever the rational linear system is real-feasible; clearing denominators gives a formal counterassignment of integer multiplicities. This is not a claim of actual zeros. Infeasibility, by linear programming duality, gives a rational certificate writing −m_1 as a nonnegative combination of the available inequality forms plus a linear combination of the equality forms. Clearing denominators yields a certificate using only integer coefficients.

This checker does not need irreducible Artin holomorphy. In particular a strategy that forces a nonnegative vector of irreducible multiplicities would impose extra assumptions not used here. One may add separately proved entire Hecke packets as new variables with their actual character rows and nonnegative multiplicities. Their rows can shrink the cone; the mere formal inclusion of an irreducible constituent does not justify doing that.

## The 20-label A₅ proof as a short dual certificate

In the notation of the frontier, one can compress the relations and transfers to
```
m_L ≤ 5m_B,
```
where B is the degree-20 field. Indeed the character table gives m_L=3m_B+2m_T−4m_A, using Tζ=AD and Bζ²=A²C in the regular identity. Apply m_T≤m_B and m_A≥0. With m_B=0, positivity forces m_L=0 without extracting the other coordinates.

The more general workflow is to generate proper-coset weights, subtract the largest constant that leaves nonnegative arrivals, and verify each candidate with the zero-multiplicity cone before ranking its support by Chebotarev density. The cone tests whether a *proved* lower bound would carry the intended conclusion. It does not assign a likelihood that the bound is true.

## A 20-label tournament atlas

There is a different geometric view of B from the 30 [Petersen darts](https://github.com/eliottcassidy2000/translations/commit/b34ed28236679eba539fb19112e643db5ad14d0a). On the five natural A₅ labels, take all *cyclic orientations of unordered triangles* of K₅, counting the two orientations separately. There are 20, and the stabilizer in A₅ of an oriented triangle is C₃: an element may rotate its three vertices, but may not reverse them or exchange the two complementary labels by themselves. Hence this is exactly the degree-20 action.

A Frobenius 3-cycle fixes the two orientations on its support; a double transposition cannot fix an oriented triangle (its stabilizer has odd order); a 5-cycle cannot fix a proper support. This gives the row (20,2,0,0) without a character calculation. To record it using one actual tournament, place an ordered sequence of 20 disjoint three-vertex blocks. Make a block cyclic iff its label is fixed, and orient all interblock arcs forward. Then the fixed-label count is both the ordinary directed-triangle count and the base-3 logarithm of the Hamilton-path count: each cyclic block gives exactly three internal spanning paths, each transitive block one, and the paths concatenate uniquely at every seam. This realizes both scalar readouts on the same board but leaves the prime-side inequality untouched.

The short certificate m_L≤5m_B comes from the general normalizer comparison (m_T≤m_B for C₃ normal in S₃) plus the character identity. It bounds multiplicities even when the observed zeta has off-line zeros; the zero-free implication is its zero-input case.
