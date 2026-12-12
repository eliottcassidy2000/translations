# All higher smoothing orders can miss the same sharp raw peaks

**Bridge:** marked scores in [riemann-hypotheses](https://github.com/eliottcassidy2000/each-problem/tree/main/riemann-hypotheses) ↔ exact moment cancellation. [Proof and discrete replay](https://github.com/eliottcassidy2000/math/blob/d1c35cfa5803460c2d1feefb01227c9226a5665d/research/grh_riemann_smoothing_sharp_discrete_prouhet_loss_20261212.md).

Fix a lowest observed order k≥1 and a scale X^θ, with 0≤θ<1. There is one sequence of increments a_n in {−1,0,1} with raw partial-sum peaks of order X^((k+θ)/(k+1)), even though **every fixed order** m≥k satisfies
```text
Σ_(n≤X) a_n (1−n/X)^m = O_m(X^θ).
```
In fact the displayed upper exponent improves with m until it reaches −k−1. The construction uses Prouhet blocks of increasing order. Their low binary digits partition each block into exact, signed copies of the lower-order cancellation pattern. Thus a lower-order observer only sees the currently active block, never the accumulated past.

**Loss and limits.** Bounds at all higher orders with order-dependent constants cannot replace an unsmoothed arithmetic bound. The sharp [fixed-order estimates](sharp-repeated-smoothing-loss-and-signed-cancellations.md) become a simultaneous obstruction. This is not a prime-supported model. For genuine von Mangoldt coefficients, any one fixed Riesz order still gives an exact GRH equivalence by its Mellin transform and the Euler product; the analytic argument does not differentiate a magnitude bound. Full exact trajectories are a different observer from these asymptotic inequalities.
