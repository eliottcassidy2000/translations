# Physical modular source tape → path-square matching parity

A precise translation of the S200 locked-position parity theorem to a finite graph observer, with its proof burden retained.

Source [physical locked O/Z tape theorem](https://github.com/eliottcassidy2000/each-problem/commit/0aa832ff136652f7e949dbe46601bd81825ce7f9). Given any actual start-one source, a retained-root binary block of length k, locked positions with fixed 0/1 values, and free positions A of size 2^r−2, form the graph on A connecting positions at distance 1 or 2. For each odd target residue modulo 2^r the parity of its physical word fiber equals the parity of perfect matchings in this graph. The matching count is a two-state recurrence; gap-two edges are forced by cumulative parity, consecutive even runs have Fibonacci matching counts. One lock has an explicit modulo-three/six criterion. An odd result guarantees physical modular occupancy uniformly in every locked-bit assignment.

**Preserved:** exact parity of each indexed residue fiber, with same physical prefix/closure and named free positions. **Reversible?** At critical free dimension this is an equivalence of the parity predicate, not a bijection of the matching choices and words or a reconstruction of exact counts. Zero parity can still mean a positive even fiber. The graph is on digit positions, not the original tournament nodes. **Proof burden:** ordinary target-height control is lost: modular surjectivity cannot be promoted to exact target coverage or Gilbreath's absolute-difference conjecture.

Related bridges:
- [Planar path-interface parity](https://github.com/eliottcassidy2000/each-problem/commit/96d1b188f1d1c50103683b3f222f6491ee4e474b): matching complement gives a complete binary response operator, without recovering original integer profile.
- [Deferred active register](https://github.com/eliottcassidy2000/each-problem/commit/aae679a05f175295d190603bd03620ae06d9c936): actual unordered path forests have exact endpoint-pattern support; support size and minimal observer rank differ.
- [Prime-power pencil sieve](https://github.com/eliottcassidy2000/each-problem/commit/154ba93224bc1f6d1088b38f27522f9369757c69): a finite congruence observer is exact for content, not for prime attainment.

These bridges suggest widening the modular source observer with physical named path constraints rather than treating a residue or binary XOR as the entire state. They do not identify Rule 90 with the perfect-matching recurrence.
