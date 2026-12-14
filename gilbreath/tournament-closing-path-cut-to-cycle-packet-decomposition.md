# Tournament closing paths → a cycle packet decomposition

The closing path counts of a marked tournament translate exactly into a sum of directed Hamilton permutation matrices by opening each cycle at every possible closing edge. Equal row/column sum C and every directed cut carrying at least C are necessary expressions in the matrix dictionary. At C=1 the cut test is sufficient for a connected permutation. Its higher-C converse fails.

Explicit witness: P=(0 1 3)(2 4 5) and Q=(0 4 1 5 2 3). The weighted sum floor(C/2)P+ceil(C/2)Q passes all cuts, but the row-to-column matching has only P and Q as choices, and P is disconnected. This failure starts at order six and C=2. It uses an orientation-compatible support, rather than an arbitrary directed matrix with loops or digons.

The translation preserves exact arc counts and global cut capacities. It loses the requirement that the same C individually connected packets account for all these cuts at once. [Pinned proof and replay](https://github.com/eliottcassidy2000/math/blob/26d30029c6deeb67a8a55a4001f2decbc4bb5cbb/research/heraclitus_chan_pak_closing_cut_gap_minimal_six_vertex_packet_20261214.md).
