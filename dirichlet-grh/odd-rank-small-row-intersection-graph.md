# The odd-rank seam forces a regular projected intersection graph

Consider an [optimal mixed cover in rank 2e+1](./elementary-abelian-minimal-proper-coset-cover.md). Let L be its shared line and project along L. The [character count](https://github.com/eliottcassidy2000/math/commit/de1af98ccdc4c5d7d30b095cc944bd51945363c6) gives s=j p^e small rows, where every additive character nontrivial on L annihilates exactly j small rows. Assume e≥2. The projected small rows are distinct e-dimensional subspaces. Each meets exactly p^e−1 of the other projected small rows, and every such intersection is one line. More precisely the graph of these intersections decomposes into cliques K_p indexed by the lines in the uncovered part of the quotient.

## Proof

Two small rows U,W avoid L and meet each other only at zero. Thus dim(U+W)=2e. Their projected spaces meet in dimension zero or one, the latter occurring exactly when L⊂U+W. This also proves distinctness for e≥2.

Every nonzero quotient point not covered by projected large rows has p lifts, all in distinct small rows. Consequently each uncovered quotient line belongs to exactly p projected small rows and gives a K_p in the intersection graph. No edge belongs to two such cliques because each pair of projected small rows intersects in at most a line. A fixed projected small row contributes (p^e−1)/(p−1) lines and each contributes p−1 distinct neighbors, giving degree p^e−1.

The same degree follows from a dual count. Fix U. Exactly p^e(p−1) characters annihilate U but not L. Each annihilates precisely j−1 other small rows. For a second row W, the number of such characters annihilating both is zero if L⊂U+W and p−1 otherwise, since the annihilator of U+W has dimension one. Hence exactly (j−1)p^e rows have disjoint projected intersection from U. Subtracting from s−1 gives the same degree.

For binary rank 2e+1, any mixed case has j=1. Its projected small-row graph is therefore the complete graph K_(2^e), with each edge labeled by the unique nonzero point on the corresponding intersection line. At a vertex those edges name precisely all nonzero points of its e-space. This supplies a concrete geometric target for higher binary ranks. It does not assert that such a labeled complete graph extends to a compatible large-row cover; the [rank-five obstruction](./odd-rank-spread-mixed-obstruction.md) already rules out that lift despite the exact count.
