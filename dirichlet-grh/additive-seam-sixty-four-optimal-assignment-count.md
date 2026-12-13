# Count the lifts, not just the 1,395 optimal masks

The [unrestricted 64-row rigidity theorem](https://github.com/eliottcassidy2000/math/commit/aaffb30873fb7a965554e4e2f2fcf68eab06b86f) closes the bracket at 224 and shows that each optimal error mask consists of the eight cosets of a common 3-dimensional subspace of F₂⁶. There are 1,395 such subspaces. The exact count of labeled row-covector assignments attaining the optimum is
```
1,395 × 2^21 = 2,925,527,040.
```
In fact **every** optimum assignment is itself a quadratic row map, not just equivalent to one at the level of its error mask.

For any mask choose a concrete quadratic three-bit pullback with that mask, using the [quadratic row construction](https://github.com/eliottcassidy2000/math/commit/8b922878594db35884ad2bbafdf24450462610c5). Every other assignment producing exactly that mask differs by a family d_i of covectors satisfying (d_i+d_j)(i+j)=0 on all pairs. Subtract d_0 and compare with row 0 to obtain (d_i−d_0)(i)=0. Then pair ij gives (d_i−d_0)(j)=(d_j−d_0)(i). This expression is linear in its second argument, hence also in its first, and is alternating. Conversely every common covector and every alternating form is invisible to all comparisons. There are six free constant coordinates and binom(6,2)=15 alternating coordinates, giving 2^21 assignments per mask. The quadratic pullback plus this affine correction is still quadratic. The distinct masks have disjoint assignment sets.

This is an all-assignments consequence of the 64-row theorem, not a claim that arbitrary maps at higher ranks remain quadratic. It also contrasts with the [A203069 translation](../greedy-integer-permutations/a203069-sparse-veto-and-local-order.md): bounded local displacement there leaves sparse, nonperiodic prime-driven events, while here optimality forces the full labeled row rule into a quotient plus a comparison-invisible correction.
