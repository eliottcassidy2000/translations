# Truth-table rigidity → Collatz parity complement → exact denominator mark

The [pinned truth-table proof](https://github.com/bjoernkjoshanssen/tt-auto/blob/968b04527849fc6e2e3b055f53733b6c06ae7fdb/TT_RIGIDITY.md) uses independent masked columns and generic comparison to recover a representative for each queried degree. Its final theorem concerns the whole degree order.

The Collatz parity complement Ω and its inverse both use the first m digits to compute the first m digits. They induce the identity on truth-table degrees. Yet for positive n, reaching the terminal cycle is equivalent to Ω(n) being rational with reduced denominator a power of three. Once the denominator clears, the absolute product of two nonzero ordinary integers with complementary parity decreases at least every two steps unless the pair is {1,2}; the zero pair is {0,−1}. For a convergent n>2, the denominator exponent is the number of even steps before first entry. The bit read loses this arithmetic mark when it passes to degrees.

This does not construct a functor into automorphism-group types or prove the denominator condition for all n. [Proof and exact examples](https://github.com/eliottcassidy2000/math/blob/753718bb363668fe18055ec2bc2b1007d936d7ce/research/heraclitus-tt-rigidity-collatz-complement-localization-criterion.md).
