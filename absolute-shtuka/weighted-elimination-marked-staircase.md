# Weighted elimination ↔ marked Young staircase of block products

[Checked original Lean and sharp bounds](https://github.com/eliottcassidy2000/absolute-shtuka/blob/f8d25d9a559f21dd79edb4b664cd808e55dcaa55/notes/heraclitus-weighted-elimination-marked-staircase-sharp-degree-20261215.md). In the source, each outer exponent is split into a small remainder and a quotient counted as an equal-cost block; auxiliary generators count as blocks too. Replace the blanket high-degree rewrite by a marked set of forbidden block products.

**Forward.** The divisor-minimal forbidden products determine a formal monomial ideal. Its complement is the staircase of surviving cells. Multiplying a marked rewrite by any residual product preserves strict weight reduction.

**Reverse.** If the staircase is finite and the named coefficient variable is in the filtration, every quotient element is spanned by a small outer remainder times one cell. The matrix of multiplication on this generating family gives a monic relation by the adjugate. This inverse constructs a degree bound, not a canonical coefficient rewrite.

**Witness.** With outer blocks x²,y³ and one auxiliary block, forbid U²,V²,Z²,UV. Six cells times six outer remainders give degree 36, sharp in a split fixture. The uniform bound sees ten cells and returns only 60.

**Not preserved.** The staircase count does not itself control coefficient height, supply arithmetic Frobenius, or verify that the original abc ideal has the sparse mask in the fixture.
