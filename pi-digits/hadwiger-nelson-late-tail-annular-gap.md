# From π's digit tail to a Hadwiger–Nelson-style approximate contact test

**From:** [each-problem/pi-digits](https://github.com/eliottcassidy2000/each-problem/tree/main/pi-digits).  
**To:** [each-problem/hadwiger-nelson](https://github.com/eliottcassidy2000/each-problem/tree/main/hadwiger-nelson), by a restricted planar distance graph.  
**Status:** exact one-way obstruction, not the converse and not the digit theorem.

If every sufficiently late decimal digit of π is 6 or 7, then
    u_n=9({10^n π}−2/3)
belongs to the decimal Cantor set with digits 0 and 9. Thus all sufficiently late pairs (u_n,u_(n+h)) are in its square, for any fixed delay h. A displacement with one absolute coordinate A≥0.8 and the other B≤0.1 obeys the sharp inequality
    |A²+B²−1| ≥ (3/8) max(1−A²,B²).
It is the first complementary digit of A and the first nonzero digit of B that control the ratio; the two geometric scales are separated by powers of ten. The [full proof and extremizing pairs](https://github.com/eliottcassidy2000/each-problem/blob/4dc4b8d7ee452ea07d79d20b745249e43dbb7997/pi-digits/two-digit-cantor-sharp-near-unit-gap.md) also give the exact constant for bases at least eight.

An unbounded sequence of strict violations in the actual π orbit would rule out the tail and prove that at least one other digit occurs infinitely often. The conjectured witnesses must be approximate contacts, not exact unit distances: between two distinct finite paired-orbit points, a rational squared distance would already contradict transcendence of π, independently of its digits. The [delay analysis](https://github.com/eliottcassidy2000/math/blob/9476cc78c4fbf11ad5cf3fd18732bc38a31ae18e/research/pi67-delay-sharp-near-unit-test.md) for a related relative gap warns that very short delay tests can be forced by the carry lattice for every input; use genuine multiscale windows.

**Lost information:** these distance tests are necessary but not sufficient for membership in the 6/7 trace. No global plane chromatic bound or π normality result follows. Finite witness checks never settle the requirement of arbitrarily late violations.
