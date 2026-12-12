# Exact time inverse between the Paley score and permutation bank

**Folders linked:** [riemann-hypotheses](https://github.com/eliottcassidy2000/each-problem/tree/main/riemann-hypotheses) ↔ [tournament-palette-banks](https://github.com/eliottcassidy2000/each-problem/tree/main/tournament-palette-banks). This compares [marked Paley scores](./paley-score-tower.md) and [multiplicative permutation-bank contrasts](./permutation-bank-and-palette-contrasts.md). It is not an arithmetic cancellation estimate.

## Data-level inverse and what it costs

Fix q and let h=φ(q). At one fixed raw residue vector v, put V=Σv and d=v−V1/h. The permutation observer A(v) acts by character convolution on the centered subspace, has first marked row d, and satisfies ||A(v)||_F²=h||d||². The augmented Paley score norm on the same d (zero-pad to P sentinels, P≥h) is √(P+1)||d||. Thus the two normalized energies agree exactly on the same raw data. Recover V separately, apply the marked row and label inverse, and either carrier recovers the other. Using the permutation operator norm instead of its Frobenius norm gives a max over modes rather than their sum of squares.

The two published GRH entries use *different time observers*: unweighted prime counts on the Paley side, and linearly smoothed log-weighted counts on the permutation side. Write π_a(x) for the first and θ_a(x)=Σ_(p≤x,p≡a) log p. Then the relevant permutation input is

    v_a(X)=Σ_(p≤X,p≡a) (1−p/X) log p = X⁻¹∫_0^X θ_a(t)dt.

The full marked Paley stream recovers π_a, hence θ_a by weighting each jump by its log, and then recovers v. Conversely decode every v_a(X), including the scalar V; the right derivative of Xv_a(X) is θ_a(X). Its jumps divided by log p recover π_a. This is an exact trajectory-level inverse, not a uniformly bounded pointwise inverse. Deterministic baselines can be subtracted on either side; integrating the natural x−2 baseline instead of x changes the principal smoothed mark only by O(1).

## A sharp obstruction to differentiating the GRH-scale bound

Even for a nonnegative 1-Lipschitz function f on [0,∞), the estimate

    X⁻¹∫_0^X f(t)dt = O(√X)

does not give f(X)=O(X^(1/2+ε)) for ε<1/4. To see the sharp scale, put triangular spikes with slope ±1, height and half-width N_j^(3/4), centered at N_j=4^j for large j. They are disjoint and globally 1-Lipschitz. The accumulated areas through X are O(X^(3/2)) by a geometric series (allow one partially intersected spike whose center is O(X)); the values at N_j are exactly N_j^(3/4).

Conversely if F(X)=∫_0^X f(t)dt is O(X^(3/2)) and f is 1-Lipschitz, use h=X^(3/4) in

    f(X)=(F(X+h)−F(X))/h + O(h).

This gives O(X^(3/4)). The same argument allows O(log X) variation per unit interval, or a count process with jumps of that size at integers, at the price of logarithms. This covers the naive differentiation scale one would get from the arithmetical observer without exploiting its special structure. The example is a formal signal (or multiply it by a fixed zero-sum two-class contrast), not a prime model or a falsification of the Dirichlet GRH equivalence. The Mellin/logarithmic-derivative argument uses the actual Euler product, which is why it can bypass this information-loss bound.

**What remains:** an estimate about the actual prime feed, or a structural criterion on its full trajectory that rules out large narrow discrepancies. Recasting a smoothed rigid tournament score as a sharp raw score by differentiation alone does not do it.
