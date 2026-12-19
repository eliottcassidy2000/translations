# Seam XOR → locate one reporting lie

Given a physical interval of power-of-two length with two certified equal endpoints, read the adjacent differences once. Their XOR is a syndrome. When it is odd, exactly one read was wrong and further reads are reliable. A chord compares its endpoint XOR against the stored parity along the interval. It doubles as a membership test for the bad edge. At a pair, use an overlapping two-edge chord rather than asking for a named adjacent port again. This is a literal finite data translation, not a forced prime-gap pattern.

[Exact budget and verification](https://github.com/eliottcassidy2000/math/blob/31a4c4ddbe455519765695c7a7c4288a79609ecc/research/heraclitus-gilbreath-dyadic-no-reread-adaptive-one-lie.md).
