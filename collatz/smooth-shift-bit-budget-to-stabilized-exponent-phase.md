# Smooth rational shift → finite bit trie ↔ unit phase (restricted)

Source problem: classify simultaneous closed {101,110} macros for smooth rational starts X=9^(-M), Y=9^(-M-h). Source [exact shift tests](https://github.com/eliottcassidy2000/each-problem/commit/c3b0a9d5af3e0a85081381b30a3626079e2501a8), [sparse tree](https://github.com/eliottcassidy2000/each-problem/commit/698695c653a9ede23e4f309a0bb0bc3ca66d0da1), [unbounded two-bit excess](https://github.com/eliottcassidy2000/each-problem/commit/fa62735569de7db34c9982258602075ea351fed0).

Map A=9^h, d=X−AY. With c_X,c_Y∈{5,7} the exact affine update is 8d'=9d+c_X−Ac_Y; require actual residues 3/1 and d' even to close both endpoint bits. Each compatible marked word pair gives exactly one M class mod2^(3L−2); conversely each admitted M class determines its marked closed pair. This equivalence is for each finite L, not for ordinary infinite exponents.

Translate failure to an adaptive sparse-bit trie: first failed length L+1 is unchanged by adding bits at position≥3L+1. At v₂(h)=1 and Hamming weight≤10 the verified finite trie yields max L=37 at unbounded height.

Translate the structured all-101 shared prefix, h=u·2^(3g−2), u=3 or5, to phase: K_g stabilizes at modulus 8^e and the normalized offset is D_g≡−14K_e 9^g mod 2·8^e. The unique principal-unit class g (mod 8^(e−1)) gives D_g≡−2 or+2, forcing e further complementary closed macros. This is a sufficient special phase construction, not a characterization of all shared prefixes or all continuing shifts.

What fails: Hamming-weight monotonic control if v₂(h) varies. Exactly two bits suffice for arbitrarily large excess beyond the shared prefix. What remains: fixed integer exponent and shift, existence of an infinite literal ordinary trajectory, complete descent. This bridge supplies no proof of unrestricted Collatz or automorphism-tower termination.