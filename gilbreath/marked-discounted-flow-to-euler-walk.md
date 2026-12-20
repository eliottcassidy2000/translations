# Marked discounted flow ↔ one returning-block itinerary near uniform

**Forward map.** A directed overlap walk with marked entrance has a discounted edge histogram. Its outgoing marginal minus q times its incoming marginal is (1−q) concentrated at the entrance. Averaging over walks preserves this law, but for moderate weights the converse can fail for a single walk.

**Interior inverse.** For q sufficiently close to one and a fixed strongly connected graph, a positive balanced target has a neighborhood in the marked flow slice made entirely of single-walk histograms. Take equal-length closed Euler blocks with ordinary edge histograms surrounding the target, and use their nearby discounted histograms as digits. Remove one feasible block weight from a large enough convex coordinate and iterate. The blocks share the same entrance, so their addresses are genuine paths, not a mixture.

**Scope and loss.** The inverse is generally not unique; timing is not recovered merely from counts. The threshold depends on the graph, and finite-discount gaps outside the neighborhood are not ruled out. There is no prime realization result. [Deterministic interior and the width-eight consequence](https://github.com/eliottcassidy2000/math/blob/4751c5f769ec1c67eb13ca9c35a31a8607736abe/research/heraclitus-gilbreath-discounted-flow-deterministic-interior.md).
