# Private tournament carry → line-graph cut code

Take a labeled tournament on a known complete graph and designate a reference orientation. Turning on just the two adjacent-edge private bits returns 1/2 for a directed path and 5/8 for a fork, under fair independent shared bits. After a known reference offset this is the XOR of two arc bits at adjacent vertices of L(K_n).

**Both directions.** A tournament gives a transcript. A connected read graph recovers a tournament up to global converse, using path XOR from a chosen reference arc. One named arrow resolves the converse. A disconnected bank admits independent flips on each component. Comparing two transcripts is taking an edge boundary in the line graph, so its exact error/erasure bound is 2t+e<edge connectivity.

The translation retains Hamiltonian path counts because reversing all arrows reverses every path. It neither follows from the common-bias score read nor confers a Chan–Pak prime count. [Proof and exact checks](https://github.com/eliottcassidy2000/math/blob/ea0cbdd050baefe36bd45f11e6a33711355f045e/research/heraclitus-tournament-private-carry-line-graph-sharp-probes.md).
