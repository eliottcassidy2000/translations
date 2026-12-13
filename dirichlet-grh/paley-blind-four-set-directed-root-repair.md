# Replace a duad by a directed corner comparison

For a blind generating four-set in the projective Paley chart, the [Klein-loop theorem](https://github.com/eliottcassidy2000/math/commit/b6197e904416500849f814329328c3d499bfc5a7) identifies the arithmetic stabilizer with A₄ and its inner kernel with V₄. It follows that a single marked relation can do two different jobs, depending on whether it retains an order.

- Mark a single corner: its stabilizer is C₃ and its image is the whole field ambiguity.
- Mark an unordered pair: its stabilizer is C₂ in V₄, so every inner class is recovered, but two board symmetries can survive.
- Mark an ordered pair: its stabilizer is trivial because the only permutation of the two remaining corners is a transposition, not in A₄. This fixes the board registration completely.

There is also an exact classification of a *one-bit sidecar*, meaning a fixed partition of the four corners into two color classes, with the two colors interchangeable. A 1+3 split, like a single corner, preserves C₃. Every 2+2 split kills the field ambiguity: its setwise stabilizer is V₄, whose three nontrivial elements act trivially on the three ways to partition into two duads. To make the four corners individually recoverable from comparisons of this last kind, two **different** 2+2 splits do not suffice: V₄ fixes all three partitions. Instead combine one 2+2 split with one distinguished point. The intersection of V₄ with the point's C₃ stabilizer is trivial. Thus the natural three-state behavior in a blind chart comes from the order-three action on its duads, while the residual four-state hidden position survives every anonymous binary balanced split.

These claims are about mark symmetries, not about uniqueness of a sign gauge or a prime inequality. They follow from the split exact sequence 1→V₄→A₄→C₃→1 and do not need a new coordinate choice.
