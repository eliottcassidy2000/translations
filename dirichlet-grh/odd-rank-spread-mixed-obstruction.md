# The mixed optimal register does not exist in binary rank five

The [Fourier quantization](https://github.com/eliottcassidy2000/math/commit/de1af98ccdc4c5d7d30b095cc944bd51945363c6) leaves one possible mixed count for p=2, rank five: three dimension-three rows and four dimension-two rows. It is impossible. Thus at rank five every optimal register is one of the two pure-size extremes (one large distinguished row with all complements small, or all large rows through the shared line).

## Completion obstruction at general odd rank

Use the [common-line equality classification](./elementary-abelian-minimal-proper-coset-cover.md), with rank 2e+1 and e≥2. All large rows contain the same line L. Their projections to the quotient by L are disjoint e-subspaces off zero. Suppose these projections extend to an e-spread of the 2e-dimensional quotient, and at most p members of that spread are omitted by the large rows. Then no mixed optimum exists.

Indeed each small row avoids L, so projects injectively to an e-subspace S. This S lies in the union of the omitted spread rows, since any point of S in a projected large row would lift inside that large row outside L. An F_p space cannot be covered by p proper subspaces: each contributes at most p^(e−1)−1 nonzero points, and p(p^(e−1)−1)<p^e−1. Thus S must be one of the omitted spread rows. Each such row has p lifts above each of its nonzero vectors, so it needs p small rows projecting onto it. But two such small rows are graphs of linear functions from S to the one-dimensional L, after a section is fixed. Their difference has a nonzero kernel when e≥2. They therefore collide outside L, which optimality forbids.

## Why the binary rank-five case is unconditional

The three projected large rows would be three disjoint two-dimensional subspaces in F₂⁴. Use the first two as horizontal and vertical copies of F₂². The third is the graph of an invertible linear map; re-identify coordinates so it is the identity. Identify F₂² with F₄. The graphs of multiplication by the other two nonzero scalars in F₄ complete these three rows to a spread: differences of distinct multiplier maps are invertible. This leaves exactly two omitted rows, within the obstruction above with p=2. Contradiction.

This is a constructive use of the difference between a projected partition and an integral lift: the projected spread can be completed, but when the vertical seam is one-dimensional, two graphs above a missing row must meet. The nonexistence is about optimal positive proper-coset registers, not an analytic RH assertion.


## Stronger completion test: the threshold is p^ceil(e/2)+1

The earlier threshold of p omitted rows can be replaced by **p^ceil(e/2)** omitted rows. In fact if a projected small e-space S is not itself an omitted row, then its intersections with the omitted full-spread rows partition S into proper subspaces, disjoint off zero. Any such partition of an e-space takes at least p^ceil(e/2)+1 nonzero parts. To prove this, let its largest part have dimension d. If d≥ceil(e/2), every other part has dimension at most e−d by disjointness. Counting the points outside the largest part requires at least (p^e−p^d)/(p^(e−d)−1)=p^d other parts. If d<ceil(e/2), each part contributes at most p^d−1 nonzero points, giving (p^e−1)/(p^d−1)>p^ceil(e/2) parts (the case d=0 cannot cover). This partition bound applies to the intersections because they are subspaces with disjoint nonzero sets, not arbitrary subsets.

So below the stronger threshold all small projections must again equal omitted rows, and the graph-lift collision proof applies unchanged. For binary rank seven it says that *any* mixed candidate would have to use a noncompletable partial spread of five large projected rows: a completion would omit four, below the five-part partition threshold of a three-space. The [independent rank-seven replay](https://github.com/eliottcassidy2000/math/commit/5732d4160611cb4e1e5dda2bcee2cc9dc837b743) already rules out both completable and noncompletable cases. This extension isolates a general obstacle beyond that finite computation; it does not claim to classify noncompletable partial spreads.
