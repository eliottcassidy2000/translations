# Affine Witt congruence grids ↔ filtered rectangular digit tests

[Proof and examples](https://github.com/eliottcassidy2000/absolute-shtuka/blob/e2122a49611f3529cfea57dca9870229a231927e/notes/heraclitus-mixed-precision-witt-shear-grid-filtered-rank-20261215.md). At one prime and common depth, start with named Witt integer slots and mixed-precision affine congruences. Multiply each equation by the required prime power, then use its marked Smith chart over the full truncated ring. Witt polynomial weights are preserved by the chart and its inverse.

**Reversible test.** Diagonal congruences fix digit prefixes. Each remaining digit of weight w contributes a factor 1+t^w+…+t^((p−1)w) to the rank series. Transport the marked centers as well when reading all ordinary Taylor coefficients up to an order; their rank series has the additional multiplicity factor in the proof. To reconstruct actual named coordinates, retain the Smith transformation matrices and affine shift; the exponent list alone only gives ranks.

**Small failure.** Keeping selected derivatives at the original addresses is not the full jet invariant. Nonlinear grid relations also break the translation: x_0y_0=0 on F3² has five points, not the size of any digit rectangle.

**Scope.** All statements are same-prime and finite, with a common slot weight normalization. The source's weighted vanishing over more general relations and arithmetic descent still carry their original proof burden.
