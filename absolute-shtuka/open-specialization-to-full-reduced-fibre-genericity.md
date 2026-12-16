# Polynomial-kernel tests ↔ generic point of the reduced fibre

**Exact map:** specialize the generic equations to an ideal J, and map the proposed tuple to its evaluation kernel K. The first source test is J⊆K. The second is K⊆√J by Nullstellensatz; together they are exactly K=√J. Conversely, a generic-point tuple of an irreducible reduced fibre satisfies both. A point generic on only one component is not enough.

**Failure of truncation:** in the fixed affine-plane family, a generic tuple on X^n+Y^n=1 has no nonzero relations of degree below n. Its field has positive-genus general-type projective completion for n≥4; the generic plane is rational. Raising n defeats any uniform degree cut. A finite list of generators of the actual K suffices for a finite radical-membership check. The certificate depends on the tuple, not merely the family.

**Provenance:** [original Lean and proof](https://github.com/eliottcassidy2000/absolute-shtuka/blob/e2a24e3ee16f394c607bd3434dae6d11fb431948/sources/heraclitus_project04_open_specialization_kernel_truncation_barrier.md). This isolates one released specialization hypothesis, not a reconstruction of global descent.
