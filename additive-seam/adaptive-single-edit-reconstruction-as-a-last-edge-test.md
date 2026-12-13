# Direct adaptive reconstruction ↔ local detection plus last-edge ambiguity

**Oracle.** A known optimum or a single promised type of row edit; query one named edge. An entire negative path must eventually give a valid fixed detection bank. The final positive continuation can still leave both of its endpoints possible.

**Exact budgets.** With q=2^n and the three-dimensional quotient, the second-cost type needs q(n−3)/2+4, the third-cost type 3q/2+1. To decode, complete only the bank stars of the two endpoints of the first changed edge. A single extra probe separates singleton stars; the cheap type then needs three quotient evaluations. The lower bound forces quotient rank into a single star on any purported cheaper unchanged path, leaving both endpoints possible when the last internal test is flipped. [Proof and exact decision-tree replay](https://github.com/eliottcassidy2000/math/blob/0c45aad2da7a6ab2bead1135c7e828269c917573/research/ramanujan_additive_seam_exact_adaptive_direct_edge_reconstruction_20261213.md).

This does not solve the unknown-baseline or scalar half-cost problems. The optimal [fixed transverse bank](https://github.com/eliottcassidy2000/math/commit/13c144d0a649299068fe1a7e564431cf2ea2cc3e) instead needs ceil(12q/7) edge queries.
