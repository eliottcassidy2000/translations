# Erdős #1033 → #600: triangle degree sums and book capacity

[Degree-sum problem #1033](https://github.com/eliottcassidy2000/each-problem/tree/main/erdos-1033) · [Fixed book-cap problem #600](https://github.com/eliottcassidy2000/each-problem/tree/main/erdos-600)

**What survives.** At a marked triangle the sum of its three vertex degrees, minus the graph order, equals the sum of its three book sizes, minus the counts of exterior triple neighbors and exterior zero neighbors. With both deficits retained, this is reversible for *total* book mass. It does not recover how that mass is distributed, nor the maximum book size elsewhere in the graph.

**Explicit failure of reversal.** The [two nine-vertex gadgets and gluing proof](https://github.com/eliottcassidy2000/math/blob/08b987ef9b06730826a7913ff78a52a1207381cc/research/erdos_1033_600_marked_ledger_nonreversibility_20261213.md) give connected graphs of common order 6k+3, common size 12k+3, and marked degree vector (2k+2,2k+2,2k+2), whose book caps are respectively 1 and 2k+1. Every edge has a page. These examples are below Mantel and isolate the information loss; they do not compare the two extremal problems under identical hypotheses.

**Transferable move.** The [reported #1033 proof's two-neighborhood step](https://github.com/1337isnot1337/solved-conjectures/blob/89f19cae8c658b15fc59b55a3bbe6fb23d64ffea/results/erdos-1033-triangle-degree-sums/both-parts.md) charges opposite deficits to disjoint sets of missing cross pairs. In #600, the analogous bookkeeping must retain the individual witness spokes: one added triangle can spend capacity on two old edges. The [one-join Hall formulation](https://github.com/eliottcassidy2000/each-problem/blob/main/erdos-600/unique-witness-capacity.md) makes that distinction exact for its restricted class.

**What remains.** A sharp asymptotic degree-sum estimate does not give either of #600's successive-cap limits. The missing step is a fixed-cap repair or obstruction that works for extremal hosts, rather than a density estimate or a construction with growing book sizes.
