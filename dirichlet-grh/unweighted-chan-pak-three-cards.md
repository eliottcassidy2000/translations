# Dirichlet GRH ↔ signed Chan–Pak three-card counts

**Status: exact equivalence; not a new GRH proof.** This is an unweighted marked alternative to [weighted triangle circulation](triangle-circulation.md) and the [sentinel-score tower](paley-score-tower.md).

**Dictionary.** For each fixed modulus, insert one pair per unit-residue prime and one per tick of a deterministic logarithmic-integral reference. Four-cycle seams keep all odd stages regular. On fixed arcs from one marked root, the baseline-adjusted difference of ordinary cyclic-triangle counts is exactly the difference between one residue's prime count and the reference. Equivalently, give each three-card its ordinary Hamilton-path count (one if transitive, three if cyclic), sum the cards through each fixed arc, and take half the centered difference.

**Inverse.** The same identity recovers each prime-count discrepancy, including the principal sector. The square-root-with-epsilon estimate on the resulting integers is equivalent by the Mellin transform to Dirichlet GRH at fixed modulus.

**What is lost.** Deleting the fixed marker pairs makes all same-size input streams identical; unmarked graph limits do not see the discrepancy. Neither the ordinary Hamilton count of the whole board nor general automorphic GRH is identified here.

[Full construction, analytic equivalence, and replay](https://github.com/eliottcassidy2000/math/blob/6444b65bc4f792a7d42849caac0fb9fe3d4ceded/research/heraclitus_dirichlet_grh_unweighted_regular_triangle_tower_20261212.md).
