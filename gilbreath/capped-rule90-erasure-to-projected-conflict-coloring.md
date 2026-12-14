# Rule 90 shape recovery → projected conflict coloring

Source: capped shape census, trusted block, fixed raw bit taps, at most two shapes per fiber. Target: one loopless bipartite graph for each known erasure index.

Map a shape to the raw bits surviving the erasure. Map each doubleton fiber to an edge of projected words. A common one-bit checksum is exactly a proper two-coloring. A raw snapshot with at least two differing bits for each collision suppresses loops after one erasure, but the projected graph may still contain an odd cycle.

Change the erasure unit from bit to whole gap and rebuild the graph. In the deepest cap-14 58-label fixture there are projected loops under a gap erasure although six distinct bit taps suffice under bit erasure. The 57-label fixture already has a singleton bit difference.

This translation certifies a finite compression task, not prime realizability or a Gilbreath wall bound. [Proof and replay](https://github.com/eliottcassidy2000/math/blob/f8f11a8a0a881a9be6399adcaabb5c44816fc4f1/research/heraclitus_gilbreath_cap14_mixed_bit_single_erasure_20261214.md).