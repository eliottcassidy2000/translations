# Tournament topology → ambient complement: the missing order of paths

**Carrier.** A triangulated sphere with its full marked tournament on the vertices; in the finite tower, an ordered sum of directed triangle blocks and a retained tree of base paths.

**Map and preservation.** Forgetting the embedding preserves the tournament, induced spectra, and marked facial triangles. Forgetting the order of a based path and keeping signed traversal counts preserves its first homology class. Both forgetful steps lose information.

**Obstruction to an inverse.** [Alexander’s horned sphere](https://pmc.ncbi.nlm.nih.gov/articles/PMC1085500/) and the round sphere admit identical marked tournaments and have homologically identical complements, but their exterior fundamental groups differ. The exact tournament model uses the same child loops and signed multisets at every depth: commutator order gives an injective tower with a nontrivial perfect limit, whereas adjacent inverse cancellation gives trivial limit. See [proof and replay](https://github.com/eliottcassidy2000/math/blob/2448e9a1cb8fcb2f5d054b2ae888d3c56147d310/research/alexander_horned_sphere_tournament_commutator_towers_20261213.md).

**Retain.** Based cyclic words, the maps between levels, and the choice of complementary side when applying this to an embedding. The abstract model works at every limiting cyclic-triple density from 0 through 1/4.

**Proof burden.** No claim identifies the model's group with the horned-sphere exterior group or gives a reconstruction of an embedding. For a genuine classification question, extract the actual maps on complementary fundamental groups and test their survival or local stabilization. The intrinsic [cyclic-face topology for Erdős #600](https://github.com/eliottcassidy2000/math/commit/709392a46a623d0369a15c8c28837dca25294ebe) is a separate, first-homology read.
