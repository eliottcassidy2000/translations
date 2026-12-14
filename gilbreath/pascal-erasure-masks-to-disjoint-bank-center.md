# Pascal erasure masks → disjoint-bank Hamming-center filters

Translate erased raw answers to an XOR mask E of inverse-zeta columns on the marked odd buckets. A fixed appended read plan chooses a common pivot basis and hence one odd-pivot mask U. Its necessary condition is d(E,U)≤r for every allowed E, for r added queries. This first direction is a bound, not an equivalence: legal raw lane plans do not necessarily realize a center.

On the original chart, the loss columns at 40 and 248 give disjoint 16-element banks with three leftover coordinates. Adding either, neither, or both to a common shift F makes their worst Hamming distance separable. Fix the leftover bits; screen a candidate in either bank against every allowance, then screen compatible bank pairs and finally the complete erasure family. This exact second step proves radius 20 for three losses, with a parity-compatible center but no 55-lane construction.

The map concerns free binary completions at the original 84,047 fixture. It does not turn transport erasures, missing raw inputs, or prime constraints into one another. [Pinned proof and replay](https://github.com/eliottcassidy2000/math/blob/9e2bc0adbaaa15cdb0bfdc87cf12f7a7aa14ef4b/research/heraclitus_gilbreath_three_erasure_pascal_radius20_20261214.md).
