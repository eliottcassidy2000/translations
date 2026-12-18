# Named contact routing ↔ independent coset-parity blocks

**Carrier and marks.** Fix the standard linear extended Hamming shore H, its coordinate labels in F_2^m, and the set D of permitted named contact directions. A register is a choice d(x) in D for each x in H.

**Exact forward and reverse.** Read the parity of x in every coset of P=span(D-D). This partitions H into independent blocks. Restrict a valid register to those blocks, or combine any legal block registers, lifting each x to its child x+e_d(x). The reverse uses each parent's unique neighbor in the full opposite shore. The partition is the exact component partition of the union of the named potential-conflict graphs. All block problems are translates. [General proof and replay](https://github.com/eliottcassidy2000/math/blob/119844b4a4f31daee327b37f23194b7fb77bb02f/research/heraclitus-witt-saturated-direction-quotient-and-independent-switches.md).

**What the readout loses.** Block parity identifies the block, not the directions chosen. In dimension 16, two whole 128-parent switches to different directions can compose in distinct blocks but never in one block; identical patch sizes do not distinguish the two cases. When tracking the load enumerator, retain the entire block polynomial, not just its support or degree. [Separate exact evaluation for three directions](https://github.com/eliottcassidy2000/math/blob/55a742923794cd510abe41ebb5cfa58b3455281b/research/split-witt-three-directions-exact-block-decomposition.md).

**Boundary.** This is finite coding descent on a fixed linear reference shore. No classification for general nonlinear shores, or integral and Frobenius transport for an absolute shtuka, is implied.
