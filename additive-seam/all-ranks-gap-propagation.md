# Gap propagation: from marked matrix comparisons to affine incidence

For the binary covector board at q=2^r≥64, the exact seam cost is q(q/8−1)/2. A minimizing bad-pair graph is eight parallel affine flats with all and only their within-flat edges. From q=32,768 onward, the next attainable cost is exactly 3q/8 above the minimum. [Proof and sources](https://github.com/eliottcassidy2000/math/blob/6966bb0372208cef3291c9da204542fc7a703689/research/hardy_additive_seam_all_ranks_after_gap_seed_20261213.md).

## What the translation preserves

The marked covector rows give an edge mask by taking the dot product of the two differences. Affine planes force an even count of bad edges. Two views of this same mask are useful: the cost over all hyperplanes separating a direction, and the degree budget around one bad edge in that direction. These yield two bounds with opposite coefficients of the same directional occupancy. Eliminating it yields a lower bound strictly above the second-cost target whenever no affine half is optimal. This preserves the *entire attained gap* under doubling, not just a density bound.

At equality the eight cliques can be recovered from the graph as its connected components. The abstract graph alone does not recover the affine labeling, the original covectors, or the ordered tournament tilings. The affine-plane incidence used by the proof must be supplied by the marked chart.

## What does not transfer

The prime-query transcript in A203069 omits some answers before observing them. Seam parity discards some information after the comparisons are formed. Neither fact implies the other, and the all-ranks result is not a primality statement. An open follow-up is to classify the second-cost masks, rather than re-proving the optimum at more sizes.
