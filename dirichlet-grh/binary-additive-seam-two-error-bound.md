# Two-error counting improves the unrestricted additive seam bound

Let q=2^e, with additive edge labels i+j on F₂^e, and let f be the fraction of failed comparisons from any assignment of covectors (no degree or translation invariance assumption). The [balanced six-set argument](https://github.com/eliottcassidy2000/math/commit/334a81715a135423a6a436ef26c6d5370370c7d0) gives f≥1/15. An overlap count of two failures improves this asymptotically:
```
liminf f ≥ 1/14 > 1/15.
```
The liminf may take a different arbitrary covector assignment at every dimension.

In a uniformly random six-set of distinct addresses with XOR zero, let Z be its number of failed comparisons. Every such six-set gives an odd balanced K₆, so Z is odd and at least one. By affine symmetry E Z=15f. The number of unordered disjoint pairs of edges inside this six-set is 45. No two of those edges can be parallel: their four endpoints would sum to zero, forcing the remaining two endpoints to coincide. The affine group is transitive on pairs of disjoint nonparallel edges, since four distinct points in characteristic two are affinely independent exactly when their XOR is nonzero. So the expected number of *disjoint failed pairs* inside the certificate is exactly 45 times their fraction among disjoint nonparallel pairs of all board edges.

If the board has M=binom(q,2) edges and fM bad ones, its fraction of such pairs that are both bad is f²+O(1/q), uniformly in the assignment. Indeed there are binom(fM,2) bad pairs in total and only O(q³) board edge pairs meet or are parallel, whereas the denominator is binom(M,2)−O(q³). Within the six-set the number of disjoint failed pairs is at most (45/14)(Z−1). Here is the sharp elementary bound: for odd Z≤5 use binom(Z,2). For Z=7, at least two of the 21 pairs meet, since otherwise deleting one edge would leave six pairwise disjoint edges on six vertices. For Z≥9 put Y=15−Z≤6. The full K₆ has 45 disjoint pairs and every edge belongs to six, so deleting Y edges leaves at most 45−6Y+binom(Y,2)≤45−(7/2)Y≤(45/14)(Z−1). Taking expectations gives
```
45 f² − O(1/q) ≤ (45/14)(15f−1).
```
The limiting quadratic factors as (14f−1)(f−1)≤0, giving the bound. This pushes beyond averaging single contacts: a dense error set cannot put all its failures into the parallel patterns that attain equality on sixteen rows. The [eight-row pullback](./binary-additive-seam-approximate-lifts.md) still gives asymptotic density 1/8. The gap remains open for unrestricted assignments; this argument does not improve or contradict the exact quadratic-map result.
