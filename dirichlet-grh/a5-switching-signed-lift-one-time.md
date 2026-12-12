# A single signed Frobenius action replaces the extra iterate

The [12-vertex A₅ switching frame](https://github.com/eliottcassidy2000/math/commit/32d83987990be57eb4816d2ae17ea1a70977bb2a) needs two temporal reads if it records only numbers of fixed vertices. The same frame can instead keep the signs on its transported edges. One signed action then recovers both absolute Dedekind knot weights without taking a second Frobenius sample or explicitly forming its next iterate.

Work on the twelve projective lines over F₁₁, and fix representatives v_i as in that construction. Lift the icosahedral projective element g to its determinant-one matrix G. Write Gv_i=c_i v_(g i), and record the sign d_i=quadratic-character(c_i) on the directed transport i→g i. Changing the representatives changes d_i by a vertex-sign coboundary. Changing the lift G to −G reverses every d_i. Thus the product of transport signs around an **even** cycle is invariant under both choices.

* Identity: twelve fixed vertices.
* Order 5: exactly two fixed vertices, as in the unmarked reading.
* Order 2: six transpositions. On each, d_i d_(g i)=−1. Indeed G²=−I: a noncentral determinant-one matrix in odd characteristic cannot square to I without determinant −1, and the only other involutory lifts of the identity are ±I. Since −1 is nonsquare in F₁₁, every transposition is negative.
* Order 3: no transposition, hence no negative even cycle of length two.

Let F be the ordinary number of fixed vertices, and let J indicate the existence of a negative two-cycle in that single signed transport. Then the dart and oriented-triangle weights on this frame are
```
w30 = F(F−2)/4 + 2J,
w20 = F(F−2)/6 + 2·[F=0 and J=0].
```
Each is invariant under changing projective representatives or the determinant-one lift. The new bit looks at whether a two-cycle belongs to the nontrivial central return, which a scalar fixed count cannot see. While the permutation cycle type alone would already suffice, the sign product gives a local test of the same separation intrinsic to the switching lift. A single signed edge alone is not gauge invariant; the closed two-edge read is essential to this particular sign certificate.

The frame can be read as a signed tournament chart or a two-sheeted transport, explaining why an ordinary tournament can still encode the scalar count while not carrying the full icosahedral symmetry. The arithmetic input remains the one-sided prime-knot inequality; this does not supply cancellation.
