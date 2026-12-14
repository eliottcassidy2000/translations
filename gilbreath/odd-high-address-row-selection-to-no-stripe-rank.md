# Marked terminal route → no-stripe minimum rank

Encode a route with at most r right turns and H odd siblings by a constant and at most H+r shifted Lucas pulses in its early-prime labels. Stitch the rows at the endpoint's low-bit cut and keep the parity where the common high address q is odd. On this parity clearing the last bit (a borrow) only introduces a column mask. Consequently every pulse remains rank one, so H+r+1 bounds the observed rank from above.

The map requires the endpoint phase, the two early row banks, and r<B for dyadic column width B. High observed rank excludes the low-budget path. Low rank does not produce a route: arbitrary rank-one summands need not be shifted Lucas pulses or satisfy the path order. Prime-prefix observations certify bounded terminal bands from a fixed deadline onward rather than moving origins.

[Proof and exact replay](https://github.com/eliottcassidy2000/math/blob/d9c6e19a3be716918539d1d5851724ab2c87a539/research/heraclitus_gilbreath_odd_high_address_no_stripe_20261214.md).
