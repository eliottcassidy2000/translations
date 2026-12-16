# Profinite scalar division ↔ marked isogeny precision

**Carrier.** An integral p-adic action preserving a named lattice, with the inclusion recorded in Smith frames. The transported action is D⁻¹ρD. A scalar ideal annihilator n describes one way to divide, not necessarily the amount of input precision the whole expression needs.

**Exact directions.** Each entry carries an exponent difference sᵢ−sⱼ. The sharp uniform input precision for k transported digits is k+max(s)−min(s). Keeping only k input digits leaves precisely p raised to Σᵢⱼ min(k,max(0,sᵢ−sⱼ)) possible output classes per consistent fibre, even for determinant one. A local scalar common to all Smith directions has no effect. Ordinary trace and characteristic-polynomial checks do not see this uncertainty.

**Failure of an unmarked transfer.** For D=diag(1,pᵃ), I and I+p^(k+a−1)E₂₁ coincide one digit below the threshold in the original frame and differ in the last transported digit. Conversely diagonal changes diag(pᵃ,1) and diag(1,pᵃ) each pay a locally, but composing them gives a scalar and cancels the end-to-end cost. An intermediate comparison still needs its named frame. Neither this test nor CRT asserts that these lattices are geometrically realized.

[Exact local theorem, explicit witnesses and original torsion Lean handoff](https://github.com/eliottcassidy2000/absolute-shtuka/blob/b148a209ef2d65ff6f79c5d7c40306bc273493bc/sources/heraclitus_torsion_profinite_isogeny_exact_smith_precision_and_fibres.md).
