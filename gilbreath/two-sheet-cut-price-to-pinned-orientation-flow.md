# Two-sheet cut price → pinned orientation flow

Start with the two named tournament sheets of an odd-order positive-parity panel. Preserve the seed labels, the split-pair mask, and the common arrows already pinned. Discarding this marking retains the folded alphabet but cannot recover the cut price.

For each seed the combined degree minus its baseline equals pinned imbalance plus twice the free outdegree minus free degree. An admissible degree band therefore becomes lower/upper quotas on outgoing free arrows. Assign each free edge a tail in a bipartite quota flow. The assignment reconstructs the sheet choices on the free unsplit pairs; the independent orientations of split pairs are not recovered and do not affect this price. To obtain an exact range rather than a bound, pin candidate vertices at both extremes.

The two-clique example passes every individual quota and the total constraint but violates the cut condition on one clique. Its failure shows why a binary address or even a per-seed statistic cannot replace marked inter-seed gluing. [Exact derivation, inverse, and example](https://github.com/eliottcassidy2000/math/blob/77e6f1ac34d9df5030add8cf3fa4bd2ef45c59e5/research/heraclitus_two_sheet_cut_spectrum_pinned_arrow_flow_20261214.md).

This translates a finite cut-cost compiler, not Hamilton-path counts, the Gilbreath integer wall, or an absolute shtuka.
