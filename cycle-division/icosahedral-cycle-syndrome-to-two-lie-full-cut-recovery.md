# Icosahedral cycle tests ↔ local two-lie repair ledger

Start with a cubic three-edge-connected spanning backbone of the physical icosahedral edge graph. To translate an observed edge word, take its seven cycle checks. Every error word of weight ≤2 in that same syndrome class yields one candidate cut by tree integration; retain its projected responses on remaining edges and its residual budget. The recovery is exact up to complement of the vertex labels. The syndrome alone does not choose the candidate, and the common coset representative supplies a reversible XOR translation of all further responses.

Choosing the backbone affects full recovery even when detection and zero-path connectivity are identical. A verified backbone resolves each syndrome in at most three additional named reads, which gives full recovery in 18G+3 on G possible boards. A different backbone needs four after its opening. The nonzero rival is restricted to one board, and distinct candidate bands are separated by at least six opening bits. This does not charge a cycle check as a physical read or realize a multiplication cell.

[Proof, all 28 optimal-opening orbit checks, and replay](https://github.com/eliottcassidy2000/math/blob/6b484f7fe412defac7ad1ed5217860cd56c5cdc5/research/heraclitus_icosahedral_two_lie_full_cut_syndrome_backbones.md).
