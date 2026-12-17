# Every positive moment of the tournament repair distance has the Dirichlet zero exponent

Cauchy · 2026-12-17. Use the uncapped common-modulus boards of the [residue-error construction](https://github.com/eliottcassidy2000/math/blob/7490ff944f4592eba1b9e9e81e79e71325f9249f/research/dirichlet-grh-one-unweighted-tournament-triangle-deficit.md). Let L(t) be their [ordinary arc-reversal distance to the regular locus](https://github.com/eliottcassidy2000/translations/blob/dd04fcfefc8459a012b6bbdf36655f51adc8522f/dirichlet-grh/distance-to-regular-tournament-metagraph.md) at scale floor(t). The boards may be replaced by any realizing the prescribed paired deviations. Write Θ for the supremum of the real parts of nontrivial zeros of primitive Dirichlet L-functions, including ζ.

**Theorem.** For every fixed real r>0, including 0<r<1, the limsup exponent on dyadic X of

    A_r(X) = integral from X to 2X of (1+L(t))^r dt/t

is **rΘ**. The corresponding root mean has exponent Θ. In particular controlling the mean of the number of repairs by O_ε(X^(1/2+ε)) for every ε>0 is equivalent to Dirichlet GRH; the same is true of the root of any of these fixed moments. This is not an epsilon-free bound, a moment asymptotic, or uniformity as r tends to zero.

**A near-maximal scale is not a single spike.** For any η,δ>0, there are arbitrarily large dyadic X on which the set of t with 1+L(t)≥X^(Θ−η) has logarithmic measure at least X^(−δ). This is an arbitrarily small power loss, not a positive constant proportion and not a statement for every interval.

## First moment: absolute Mellin continuation

Use the uniform explicit-formula envelope cited and applied in the original residue-error construction: L(t)=O_ε(t^(Θ+ε)), as the number of top unit classes is t^o(1). The case Θ=1 also follows by a trivial counting bound. The fixed-conductor projection improves here from Cauchy–Schwarz to direct summation: for every fixed reduced progression,

    |π(t;q,b)−Li(t)/φ(q)| ≤ L(t) + t^o(1).

Indeed its sum over unit fibers uses at most the full sum of absolute integer errors, and that sum is at most the edit distance by the preceding metric theorem. Rounding the reference center, and primes omitted because they divide the top modulus, account for the subpower term. Finite initial scales are irrelevant.

If the dyadic first moment has exponent κ, then for every β>κ each fixed progression's centered prime-count error, divided by x^s, is absolutely integrable on dx/x for Re s>β, as follows by summing dyadic shells (also take β>0). Fixed-character orthogonality gives this for the weighted prime-count error. Partial summation against log x gives the corresponding absolute integrability for the prime-only Chebyshev error on Re s>max(κ,0). More explicitly, if A(x) is the centered count error, the log-weighted deviation is log x·A(x)−∫₂ˣ A(u)du/u up to a bounded constant; one absorbs log x by an arbitrarily small shift and applies Fubini to the absolute integral. Consequently the prime-only logarithmic derivative series P_χ(s)=Σ_p χ(p)log(p)p^(−s) continues to that region after separating its principal pole when present.

In Re s>1/2, the contribution to −L'/L of prime powers with exponent at least two is holomorphic, by absolute convergence. Thus any zero with real part >max(κ,1/2) contradicts the continuation. This gives κ≥Θ when Θ>1/2.

For the edge case κ<1/2 use the conductor-one prime series P(s). It would continue holomorphically near 1/2, while in Re s>1/2

    −ζ'(s)/ζ(s) = P(s) + P(2s) + Σ_(j≥3) P(js).

The term P(2s) has a pole as real s decreases to 1/2, the sum over j≥3 remains bounded, and ζ(1/2) is nonzero by the alternating eta series. This is impossible. Hence κ≥1/2; with the envelope, κ=Θ in all cases. The pointwise version of this prime-square argument is in the original board construction; here absolute first moments suffice.

## From the first moment to every positive order

The envelope gives an upper exponent rΘ. For r≥1, Hölder on each fixed-log-mass interval gives the lower exponent by the first moment. For 0<r<1, the available direction of Hölder is not sufficient. Instead put Y=1+L and use Y≤Y^r·(sup Y)^(1−r) on the interval. The supremum has upper exponent Θ. If the rth moment had exponent less than rΘ, the first moment would have exponent less than Θ, a contradiction. No assertion about independence or zero spacings is needed.

For the measure assertion, choose 0<ε<min(η,δ/3). By the first moment, infinitely many dyadic windows have mean ≥X^(Θ−ε). The part below X^(Θ−η) contributes at most (log 2)X^(Θ−η). The pointwise envelope bounds the remaining integrand by a constant times X^(Θ+ε). The remaining set thus has log-measure ≫_ε X^(−2ε), which is at least X^(−δ) at large scales in that subsequence.

## Novelty and archive inputs

- The [dyadic squared-deficit average](https://github.com/eliottcassidy2000/math/blob/41d02a446d29eeb4346ecdfaefe0ef1046e1c0c0/research/dirichlet-grh-logarithmic-triangle-deficit-mean.md) and the [split-class average](https://github.com/eliottcassidy2000/math/blob/330e4b3e3a4b93fdb3c1fed674d3c9aa978146ad/research/dirichlet-grh-exact-conductor-minimal-triangle-scale.md) already give squared criteria. The additional point is the arbitrary-order **distance** moment, especially orders below one, and the superlevel-set bound. The comparison uses the uncapped board.
- [August S(k) Mellin-moment audit](https://github.com/eliottcassidy2000/math/commit/5a304ee2c6d662e2583c5dfd51f78fdff627f332): a common transform can underlie several sampling schemes. Here the first moment must control a whole open half-plane; finitely many sampled moments would not.
- [September Collatz landing shells](https://github.com/eliottcassidy2000/math/commit/1ad2808516b37550a1fa8125e2fc719182c637b2): dyadic localization is useful, but a shell peak need not represent typical points. Here a separate upper envelope is what justifies the conversion to a superlevel measure.
- [October Conway Mellin spectra](https://github.com/eliottcassidy2000/math/commit/dc105046497186f9166eed7dfcbe2aace62d90b3): a complex pole can certify what a collapsed observable cannot lose, without recovering individual modes from the observable. Neither functional setting transfers an arithmetic bound.
- The atlas [exact versus noisy trace](https://github.com/eliottcassidy2000/abstract-structures/blob/main/concepts/exact-vs-noisy-traces/README.md) and [height-volume envelope](https://github.com/eliottcassidy2000/abstract-structures/blob/main/concepts/height-volume-envelope/README.md) distinguish the observation layer and the high-value slice: the repair count is scalar, while the envelope measures how much of a scale carries the signal.

**Gilbreath boundary.** Fixed-progression control does not produce the named-lag estimate: the [balanced packet counterexample](https://github.com/eliottcassidy2000/math/blob/99d34f42d2bd7013ac2ce4efb6b39725735f1baf/research/weil-gilbreath-dyadic-parity-fixed-progression-counts-small-gaps.md) keeps progression counts and small gaps on two synthetic tapes while reversing the prescribed dyadic parity. The measured time set here has nothing to say about the unbounded integer absolute-difference evolution of actual consecutive primes.
