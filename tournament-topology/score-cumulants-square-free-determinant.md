# Random tournament scores ↔ a determinant on the marked skeleton

The exact law is about distinct marked vertices. Give each comparison edge an independent fair orientation, write X_i for its signed incidence sum at vertex i, and work in the rational algebra t_i²=0. For any simple marked comparison graph with adjacency A and diagonal T=diag(t_i), the coefficient for the product of (X_i²−deg(i)) over selected marked vertices is encoded by

    det(I+2TA)^(-1/2) exp(−tr((2TA)²)/4).

If vertices outside the marked subset are present, take their degrees in the original graph and A only on the marked vertices: an edge to the exterior cannot survive this expectation. The trace correction is necessary: an edge walked back immediately is not a simple cycle. For a complete mark set, write S=Σt_i to get exp(S−S²)/sqrt(1+2S). This is not an ordinary one-variable moment generating function.

**Recoverable:** all distinct-vertex centered square moments; the first nonzero distinct-vertex dependence on a sparse graph occurs at its girth. For a shortest induced cycle the mixed cumulant is (-2)^length. An induced forest factors for every collection of even score reads. More general even or odd reads are described by vertex-specific Walsh coefficients over the connected supports.

**Not recovered:** all repeated-vertex cumulants of the total triangle count, or the Hamilton-path count of a particular tournament. The same proof gives the exact covariance between balancing weight and triangle deficit, with opposite first corrections in even and odd sizes.

[Proof and replay](https://github.com/eliottcassidy2000/math/blob/63f91454ea164f003d1b6933483024eb52910821/05-knowledge/results/fermat_tournament_score_cumulants_determinant_and_exact_covariance_20261213.md)
