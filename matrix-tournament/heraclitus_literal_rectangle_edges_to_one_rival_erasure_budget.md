# Named rectangular table cells ↔ one-rival physical edge tests

**Carrier.** Let an a-by-b table have independently named positions. Vertex labels are the disjoint row and column indices; edge (i,j) is the physical contact that reads precisely cell (i,j). The allowed word set is the zero table together with its complete row indicators and complete column indicators. The task is zero versus nonzero, not identification or multiplication.

**Two directions.** The inverse sends each crossing edge to its row and column indices. An unread row or column indicator remains a live rival after exactly those zero or erased reports that fail to cover its vertex. The bijection preserves the physical name, all single-rival worlds, and nonrepeatable located erasures. In the live-zero branch, a cell with two uncovered indices retires two rival worlds.

**Exact invariant.** For a≤b and e<a missing reports, unrestricted depth is e+b+k, with k(k+b−a)≤e maximal; fixed depth is b(e+1). For two erasures, the two-batch depth is b+4 on square boards, b+3 when a<b<3a, and b+2 when b≥3a. On a 3-by-5 board the three budgets are respectively 7, 15, and 8.

**What fails.** Passing from addresses to cell values need not be injective: an all-zero value table collapses every physical contact to the same number although it retains distinct labelled cells. At the other extreme a pooled parity of row tests may identify one of several rival regions with a single report; it is not one literal crossing edge. No ratio-label reconstruction, unmarked tournament tiling or multiplication tensor follows from this map. For a modular Collatz table verify the actual available contacts and rival incidence classes before using any depth formula.

[Exact derivation and minimax replay](https://github.com/eliottcassidy2000/math/blob/42ff8fa4d37369e50970718dfd068c948142f126/research/heraclitus_shared_edge_rectangular_erasure_rectangle_thresholds.md); [older minimum-cut graph dictionary, different readout](https://github.com/eliottcassidy2000/math/blob/4f1fcbb6695119f997386693b12f4373eb83b46b/05-knowledge/results/ramanujan_bipartite_pair_erasure_budget_20261211.md).
