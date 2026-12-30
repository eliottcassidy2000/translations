# SC lane doubling: two exact translations with different information loss

Sources: [reciprocal skew lift](https://github.com/eliottcassidy2000/each-problem/commit/8936623c9f2dce1a10472dda708c0b0f9e550fa5), [marked Pfaffian and repeated-label compiler](https://github.com/eliottcassidy2000/each-problem/commit/cff61a1e380c03be45469cd94b2f3f81d98c63c3), [lexicographic doubling counterexample](https://github.com/eliottcassidy2000/each-problem/commit/8bd0e49de02d50b4707be80bef233c37b221415a).

**Carrier:** each base label i has two actual sites i₀,i₁; same lanes follow T, different lanes follow T^op, own pair i₀→i₁. This is not lexicographic blowup T[K₂].

**Determinant translation (exact):** for any physical subset U, peel all full pairs by integral congruence. The cross contact matrix has both rows proportional to (1,−1), so the 2×2 unit alternating pivot has zero Schur correction. Only singleton labels J survive, giving signed diagonal conjugate of S[J]. Full pair contributes two Smith units, absent pair contributes none. Consequently the full multivariable determinant polynomial is
det(I+K diag(x))=Σ_J det(S[J])∏_(i∈J)(x_i0+x_i1)∏_(i∉J)(1+x_i0 x_i1).
This is exact and recovers the named base skew minors/all induced Smith factors.

**Hamilton translation (exact):** each actual path projects to a word with two occurrences of every base label. Consecutive distinct labels fix lane XOR (0 along T, 1 against it), and equal adjacent labels require XOR 1. Prefix parity z determines lanes from a single initial lane x. Each two occurrences of a label require z-difference 1. For the adjacent repeated label set R, every internal arc requires starting lane 0, so all requested initial x=z_a must coincide. Thus compatible word gives exactly 2 paths if R empty, 1 if all pins agree, otherwise none. Base switching preserves duplicate parity but translates internal pins by the named switch bit, yielding only even Walsh terms per word.

**Exact information-loss boundary:** every base switching changes the singleton skew minor by diagonal congruence, so even the entire named doubled principal-minor and Smith deck may remain fixed. However switch vertex 2 of transitive row masks (0,1,3,7,15) to get (4,5,24,3,11); doubled Hamilton counts 14937 and15461 differ. Moreover identical full odd-cycle conflict polynomial 1+x need not give equal H(B), and strict H order can reverse. The determinant pass loses the very pins preserved by the word pass. The ordinary lex doubling also fails to preserve odd-order regular extremality: Paley7 vs interval7 swap rank after K₂ doubling, within the targeted SC∩SF competitor class.

**Next test:** characterize which switching changes preserve every internal pin term, or bound the high-degree word sum from the actual pinned subsets. No general Hamilton maximum follows from the reciprocal eigenvalue identity.
