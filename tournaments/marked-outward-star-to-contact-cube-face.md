# Tournament reversals ↔ face orbits of contact cubes

[Complete proof and order-nine implementation](https://github.com/eliottcassidy2000/each-problem/commit/164c77e78c5163d33aeb66a5526ad9dc4ae84d19) following [minimum-score augmentation](https://github.com/eliottcassidy2000/each-problem/commit/1238dceef11d66aa0d24a564b3798caeb30cd125).

**Input.** An n-site tournament up to ordinary relabelling, a marked vertex and k of its outgoing edges, unordered. Delete the vertex to obtain the base P. The k marked heads become the free coordinates of a cube face, other contacts give the fixed bits. Changing the isomorphism of the base acts by Aut(P), so keep the full face orbit. Conversely the all-ones corner restores the tournament with its marked outgoing star, and the opposite corner performs the simultaneous reversal.

At k=0 this gives rooted boards. At k=1 the arc recovers its tail, so there is no redundant vertex mark. Retaining only two unrooted endpoint IDs forgets the face orbit: at order nine 26 ordered nonloop class pairs each represent four darts. The inverse dart changes root and need not be in the same base cube. At k=n−1 this is ordinary source addition. The missing step for larger censuses is efficient orbit generation, not determination of adjacency from a scalar score.
