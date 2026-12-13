# Odd balanced subgraphs are exact certificates against a binary seam lift

Use the [affine dual partition](./binary-seam-affine-dual-partition.md) for a given projected binary hyperoval with q=2^e small rows U_i in V=F₂^(2e). Label the edge ij at both endpoints by the same ambient vector v_ij∈U_i∩U_j. Call an undirected subgraph balanced if the vector sum of its incident edge labels at each vertex is zero, in that vertex's U_i.

A lift exists **if and only if every balanced subgraph has an even number of edges**. This holds before or after checking the separate condition that the holes admit a large-row complement.

Define a binary linear map ∂ from edge vectors into the direct sum of the U_i by sending edge ij to the vector with v_ij in blocks i and j. Its kernel is exactly the balanced graph space. The equations b_i(v_ij)+b_j(v_ij)=1 say ∂ᵀb is the all-one edge vector. Over F₂ this is solvable iff the all-one vector annihilates ker ∂. A single odd balanced graph is a finite no-lift certificate. If a lift exists, the number of actual bit assignments is 2^(eq−rank ∂); changing the ambient splitting gives a subspace of assignments of dimension dim(span_i U_i).

## Minimal support and near-lift cost

A nonisolated vertex in a balanced graph has degree at least three, since incident labels are distinct nonzero vectors. In binary rank e=2, the only possible nonempty balanced graph is the full K₄ (every active vertex must have all three neighbors), and its six edges are even. So **every** projected rank-two binary hyperoval lifts to an affine partition, whether or not a large-row complement exists. The [rank-five impossibility](./odd-rank-spread-mixed-obstruction.md) genuinely concerns the latter stage, rather than the linear sign gluing. The sign equations there have rank five and eight homogeneous-coordinate bits, hence exactly eight solutions before quotienting by changes of splitting.

More generally a set F of illegal edges can be prescribed as the entire error set iff, for every balanced graph C,
```
|F∩C| ≡ |C| mod 2.
```
Apply the same argument to ∂ᵀb=1+1_F. This is stronger than merely requiring each odd obstruction to meet F. In particular k pairwise edge-disjoint odd balanced graphs force at least k failed contacts under every sign assignment. By the affine Parseval identity that forces squared covering defect at least 4k. Thus the triangle/circuit view can give a quantitative obstruction with no need to enumerate sign assignments or affine flats. These are finite linear certificates on a proposed projection, not an assertion that every nonorthogonal doubly dual hyperoval has an odd obstruction.