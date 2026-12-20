# Visible four-gap triangle plus a wheel phase does not invert to prime adjacency

**Forward map.** Take a run of odd primes and retain five of its labels. Normalize the first retained prime to offset zero, retain the four adjacent-to-retained half-gaps, and record the starting phase modulo 29#. The half-gaps determine every entry of the retained Gilbreath difference triangle, and the phase determines every divisibility flag through 29 at every fixed position.

**What cannot be inverted.** For the marked four-gap chart with alternating half-gap choices {3,5},{4,6},{3,5},{4,6}, each of the 82 admissible named inside positions is realized as the one skipped prime in a pair that agrees on both visible objects. One member has no skip and the other has exactly that one skip. This is an exact non-injectivity certificate, even if the reader sees the full triangle and all wheel flags. It is stronger than merely exhibiting a locally admissible skip pattern: both members are actual prime intervals.

**Marks needed for reconstruction.** The named interior primality tests were forgotten, not just the number of skipped primes. A query that depends only on the same phase and visible displacement cannot add information. The result bounds the chart with this fixed wheel; it does not prove the assertion for every wheel or infer anything at the prime-2 wall.

[Pinned complete witness table and trial replay](https://github.com/eliottcassidy2000/math/blob/030846339e9e43d8b0e124e645c1fbc00f41b9fa/research/heraclitus-gilbreath-all-eighty-two-skip-offsets-wheel29.md).
