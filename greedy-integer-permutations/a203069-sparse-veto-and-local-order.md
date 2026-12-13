# A203069: coverage by sparse vetoes, chronology by bounded windows

[OEIS A203069](https://oeis.org/A203069) starts at 1 and always chooses the least unused positive integer of opposite parity for which the adjacent sum is composite. Take the supplied sharp displacement 8 and jump 11 results as input; the following argument is separate and does not reverify the computer certificates.

## A general mechanism behind coverage

On step n the current value selects from a single parity rail. Among that rail, a residue class modulo 3 makes every sum divisible by 3 (except possibly the sum 3). These candidates are spaced by 6 as integers. Fewer than n/2+1 members of the required rail are used, so this gives a uniform O(n) bound on the selected value, regardless of the current value.

More generally a greedy alternating selector with O(n) output cannot omit any label forever if its set of forbidden neighbors up to X has size o(X) for each fixed label. Indeed suppose m is forever missing. At all sufficiently late times each new selected label exceeds m, because there are only m smaller labels. Every time the greedy rule is on m's rail it therefore rejects m. The preceding labels are distinct and lie in [1,O(n)] through time n. This would give n/2−O(1) forbidden neighbors of m there, a contradiction. For A203069 the forbidden neighbors on the other rail are translates of primes, whose counting function is o(X). Thus coverage is a sparse-veto conclusion, not a consequence of a finite-state guess. The same argument works for any finite wheel certificate supplying a linear ceiling and any fixed-label veto family of sublinear size.

## Two different distance registers

The supplied bound |a(n)−n|≤8 implies that its inversion tournament differs from natural chronology only on pairs of positions at distance at most 15: if i<j and a(i)>a(j), then j−i<16. So a walk in numerical order transformed by this permutation has a bounded-width inversion register, in the spirit of the [fixed-lag tournament chronology](https://github.com/eliottcassidy2000/math/blob/7b6f5a5d7ec18eecdcd3409c78257d2ee67e3bb2/research/tournament_chronology_four_lag_20261213/README.md). The jump bound also gives a different carrier: the graph of consecutive output values has only edge lengths 1,3,5,7,9,11 by parity. Coverage, bounded inversions, and that path carrier are different properties.

For the additive seam this distinction matters operationally. Merely reordering the 64 rows by a bounded-displacement permutation, and transporting their binary addresses and covectors with them, preserves every defect and cannot tighten the 216–224 bracket. A useful transfer must establish an independent restriction on how defect supports move relative to the affine hyperplanes, just as the modulus-three wheel supplies an independent existence guarantee before the sparse-veto counting begins. This is a translation and a general coverage lemma, not an improved seam error bound.
