# Greedy displacement and additive-seam repair profiles

[Proof and exact replay](https://github.com/eliottcassidy2000/math/blob/f7140087b18476360cccbf54a9c2413359a583c8/research/additive_seam_gap_after_224_and_128_row_944_floor_20261213.md).

These are two different locality constraints, not literally equivalent problems.

- The [A203069 arithmetic certificate](https://github.com/eliottcassidy2000/math/blob/d8dd131d0782519de8222ce4be5daaf051701f2d/05-knowledge/results/a203069-sharp-window-and-isolated-prime-displacements.md) tracks occupied slots, the preceding output and consistency of primality tests. Displacement at most 8 plus adjacent jumps at most 11 imply at most seven *simultaneous* holes, even though either numerical bound alone tells less. Seven is possible for an abstract parity-preserving permutation. A prefix census for the actual greedy rule sees four; this does not prove a global maximum of four.
- In the additive seam, the cheap cross-half choice is an affine function in a prescribed fiber coset. Phase distances share parity, and two affine words differ on at least half the half-board. This forces a crossing gap of eight once an optimal half has been found. Without such a half, directional parities and Walsh inversion put the excess of each parallel pair of halves into a divisible binary code. Its length must lie in an explicit numerical semigroup.
- This gives a gap after the exact 64-row minimum 224: any nonoptimum has at least 232 errors. At 128 rows it gives the unrestricted bracket 944–960. No lexicographic order, primality hypothesis, or greedy update is assumed in those repair bounds.

**Loss ledger.** A bound on ordered displacement does not encode all allowed arithmetic transitions; a divisible code length does not encode every realizable row-covector assignment. Thus neither observer can be inverted merely from its scalar bound. The remaining repair step is excluding or realizing one of the admissible 128-row counts.
