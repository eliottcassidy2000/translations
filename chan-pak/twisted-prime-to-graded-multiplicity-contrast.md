# Twisted-prime attainment ↔ odd/even maximal-grade multiplicity contrast

[Proof](https://github.com/eliottcassidy2000/each-problem/commit/4fe611b52e31480580e2468eb5429cbcc34ec2cb), S6113, extending the window-endgame grade detector. Fix an attained odd prime p≠7, s,r≥1, k=s+r. Compare actual tournament heights E=7^(2s)p^r,O=7^(2s+1)p^r. Both have maximal SCC grade k, independent of attainment of 7p.

At a common sufficiently large order n, apply exact k-th forward difference to both unlabelled class-count polynomials, giving E_k,O_k. Write B=b49,C=b343 for the finite counts of actual strong cores. Then
B O_k−s C E_k = r B E_k b_(7p)/b_p.
The left side is strictly positive iff a strong 7p core exists, and zero iff no such count exists. The proof uses the additive nonnegative defect of each strong component: e+2f−2 for e=v7 and f=Ω(other factors). Even lane spends zero, odd lane spends one. This forces the entire exceptional species inventory and multinomial count.

The map is exact and reversible for recognition (given the named p and actual class counts), not necessarily efficient. The contrast remains meaningful even after higher 7 valuation erases the ordinary grade signal. **Proof burden:** no uniform positivity estimate over every fixed eligible p-ray, no construction of all prime cores. A related electrical scalar can recover species in a finite library; that is a separate exact observer, not a positivity proof.
