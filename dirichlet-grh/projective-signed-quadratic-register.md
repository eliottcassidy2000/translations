# The quadratic switching read works on every odd Paley projective line

Let q≡3 mod 4 be an odd prime power and mark the q+1 lines of F_q². Give them the skew tournament signs χ(det(v_i,v_j)), using the quadratic character and chosen nonzero representatives. The determinant-one action gives signed permutation matrices M_h as in the [icosahedral chart](https://github.com/eliottcassidy2000/math/commit/e4301dff8140d3547689564475b3523b0880c558). For the projective class g of h, one gauge- and lift-invariant read (Q(g)=\mathrm{tr}(M_h^2)) has the exact table:

```
projective action       identity   involution   nonsplit*   unipotent   split*
Q                           q+1       −(q+1)          0           1         2
```

Here the stars exclude identity and involutions. For any nonidentity, noninvolutory g, h² is noncentral and has exactly the same eigenlines as h: if h has two eigenvalues, squaring them could coincide only for opposite eigenvalues, when the projective class would be an involution. A noncentral unipotent stays noncentral when squared in odd characteristic. On any fixed eigenline the return sign under h² is +1 because its eigenvalue is a square. A projective involution instead has h²=−I, with nonsquare scalar −1 and no fixed vertex. This gives the table directly.

In particular one scalar recovers the number F of fixed lines, and with it the Frobenius characters of all ordered distinct-root registers: the r-root weight is F(F−1)···(F−r+1). On three distinct labeled lines the pointwise stabilizer is trivial, so the three-root register is a union of free orbits, and its weight is supported only at completely split primes. The one- and two-root registers are smaller and have different supported classes. This links the quaternionic A₅ example to a uniform projective tournament construction rather than matching the number twelve alone.

What this scalar does not retain: two nonsplit elements of different order that are not involutions have the same Q. It is therefore insufficient for arbitrary permutation characters of the projective group. In particular the A₅ triangle/dart decoder based on different element orders must not be transplanted wholesale: it works there because the types needed by those particular registers already separate. For a Galois problem, the read supplies named Frobenius weights but not their prime-knot inequalities.
