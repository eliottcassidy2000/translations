# Direct edge detection ↔ local linear span

**Exact equivalence with a known baseline.** Let K be the common fiber direction, and let S_v be the span of the differences incident to v in the fixed query bank. An edit d at v goes unseen iff d annihilates S_v. For second-cost edits, detection of all possibilities is equivalent to K⊆S_v at every vertex. For third-cost edits, the criterion is instead that S_v project onto V/K. Basis Cayley graphs attain both degree lower bounds.

**Two-edit loss.** After every one-row signature is visible, two edits can cancel precisely if each singleton signature consists of their shared bank edge. This is a discrete obstruction beyond the local rank checks. See the [proof and replay](https://github.com/eliottcassidy2000/math/blob/1c29d647425ef6b2bff51c03de940417ab81ed54/research/ramanujan_additive_seam_direct_edge_detection_banks_20261213.md) and the [different half-cost oracle](sparse-half-cost-reads-as-subspace-blocking.md).
