# Marked tournament cuts: transport, compression, and adaptive recovery

Fix the Hamilton spine 1→…→n and let x_ab be the backward bit on each non-spine chord a<b. Cut k lies between k and k+1. The static cut k is open precisely when no backward chord crosses it. These are the cuts of the [marked reachability chart](physical-lines-and-reachability.md). Single-chord flips are not the literal blue/black complement moves.

## Raw transport costs cubic; producing the topology does not

Place the n−1 named readers on a line, one unit apart. Give each reader every chord bit crossing its cut. The bit x_ab is copied to readers a,…,b−1. This is the independent shared-data model of [Arithmetic tensor geometry](https://github.com/openai/math/blob/main/preprints/Arithmetic-tensor-geometry-December-11-2026/build/main.tex).

In the exact wire model with local maps, the raw copy tensor costs exactly C(n,3) wire-bits. Across the gap after reader k there are k(n−k−1) independent bits recorded on both sides. The flattening has rank 2 to this power: unique recorder bits factor out locally, while every shared bit contributes a rank-two equality tensor. The total log-rank over gaps is therefore a lower bound on wire cost, since a dimension-d wire of length l pays l log₂(d), one log-d contribution per gap. Putting a binary wire on each unit interval which a chord spans attains equality. The sum counts triples a≤k<b−1, equivalently triples of distinct vertices.

The static cut mask has a different transport problem. Give each chord to its left endpoint, scan clockwise in spine order from left to right, and remember the largest right endpoint of any backward chord so far. A cut is closed exactly when that endpoint exceeds the cut index. Sending only that index uses O(n log n) wire-bits. This is an upper bound, not a sharp lower bound for the static output.

## Access to the dynamic law recovers the board, but needs quadratically many exact probes

For a subset S of cuts, H(S) is the first number of single-chord flips at which all cuts in S can be open. Equivalently H(S) counts the initially backward chords whose cut intervals meet S. For independent rate-one Poisson flip clocks at t=(log 2)/2, the probability all cuts in S are open is (3/4)^m · 3^(−H(S)), where m counts all free chords touching S. Thus a single *exact* coalition probability gives precisely one H probe.

An upper bound of O(n²) fixed probes follows from an interval inverse. Write U for all cuts and B(i,j)=H(U)−H(U minus the cuts internal to [i,j]). Then B counts backward chords entirely inside the vertex interval [i,j]. The mixed difference B(i,j)−B(i+1,j)−B(i,j−1)+B(i+1,j−1) gives x_ij.

**Lower bound, even with arbitrary adaptive coalitions.** Put m=n−1 and r=floor(m/2). A specific checkerboard board needs at least floor(m²/4)−3 exact coalition probes for deterministic recovery. For a randomized strategy that succeeds with probability at least 1−ε on every board, the expected number on the same board is at least (1−2ε)(floor(m²/4)−3).

To prove it, take x_ab=(a+b) mod 2 on every free chord. For every i≤r<j with j−i≥3, toggle the four entries with left endpoints {i,i+1} and right endpoints {j,j+1}. All four are free, and their changes alternate signs. In H(S) they cancel unless both i and j lie in S and S contains no cut strictly between them: an interior cut meets all four intervals, and without one the two endpoints act on their own respective rows or columns. With both endpoints and no interior cut, exactly three intervals meet S, giving change ±1.

Thus this alternative differs from the checkerboard transcript only if (i,j) occur as consecutive named cuts in a queried coalition. A single coalition can have at most one consecutive pair straddling the fixed middle gap. There are r(m−r)−3 eligible alternatives for n≥5 (the three omitted pairs have gap at most two). On the checkerboard, an exact deterministic strategy must distinguish every alternative, one per query. For random strategies couple both runs with the same random seed: their paths are identical up to the first distinguishing query, so the probability of ever querying it is at least 1−2ε by the two correctness guarantees. Sum these probabilities over all alternatives. The bound concerns exact coalition probes, not samples or all kinds of joint observations.

The underlying tournament therefore admits three very different measurements: cubic raw-copy cost, a near-linear upper cost for the static mask, and quadratic exact-query recovery even with the dynamic response law. None of these is a statement about an absolute shtuka.
