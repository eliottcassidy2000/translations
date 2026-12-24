# Prescribed root pairs to named vacancy switches

Source: [S6125](https://github.com/eliottcassidy2000/each-problem/commit/7ba385233e926af2d8049c8902d1756ad16bed80). Work conditionally in the rooted Moore-57 (or Hoffman–Singleton) branch chart. Relabel the target pair h0,h2. The seam is a permutation on the ordinary slots, with a named vacancy moved by star transpositions. The physical switch operation must preserve the named matching addresses.

- Odd initial seam-cycle count: merge cycles into one, pad the switch sequence by paired inverse swaps, then use the one-cycle chord splice.
- Even initial count: select distinct B,C=chord(B) and a vacancy A outside the pair, avoiding identity after two initial swaps. Introduce the two distinct tokens at steps 0 and 2. If the interim count is m−2, choose a merge so that the count after three steps is odd and at most m−3. Merge, pad to d−2, split between the marked tokens, isolate the star. The two cycles carry h0 and h2 separately.
- Remove B→h0 and h2→C; insert B→C and h2→r→h0. The resulting cycle hits both requested incident edges.

The source gives the full construction and finite replay. A permutation parity check alone cannot select the named tokens. This is a sufficient constructive rooted Hamilton extension, not a solution of Moore existence; no involution is assumed.
