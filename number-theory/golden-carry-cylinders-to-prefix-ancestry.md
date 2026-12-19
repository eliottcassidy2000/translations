# Golden carry cylinders → prefix ancestry

**Carrier.** For depth h, store the h-bit word of c_h=floor((2^h−1)α) read from low bit to high bit. Keep the length even when its last bit is zero. A carry address occupies a depth when its low-bit stream starts with that word.

**Exact translation.** Intersecting cylinders are comparable by containment, precisely the prefix relation in reverse direction. The marked prefix forest records first arrivals: depth-m nodes give disjoint cylinders with total mass Σ2^(−h). Binary labels plus lengths recover the finite cylinder system; the unlabeled forest and levels recover the counts and masses, not the addresses. For instance simultaneous low-bit flips preserve containment and levels but change the cylinder at level one.

**Efficient input.** For the golden α, a single certified integer square root extracts enough binary digits for the full scan. Compare the shifted suffix to the head to recover the subtraction borrow; low-bit bucketing only filters exact prefix comparisons. No fourth mark occurs through 1,048,576. The probability of a later fourth mark is at most 2^(−1,048,576) under uniform 2-adic addresses.

**What does not transfer.** Neither this finite certificate nor the Haar bound gives occupancy for prime labels or the wall anchored at 2; on a restricted address set the measure can differ from Haar. [Original cylinder certificate](https://github.com/eliottcassidy2000/math/blob/ffe19d11729adbfc1b2378b935bf98a5d3ee7348/research/zeckendorf-carry-stack-first-triple-certified-tail.md); [proof and exact replay](https://github.com/eliottcassidy2000/math/blob/706a3f8da797e75a2e59d26c87fc712c04f32894/research/heraclitus-golden-carry-stack-single-root-million-level-certificate.md).
