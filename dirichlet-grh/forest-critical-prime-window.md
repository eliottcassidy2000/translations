# The forest cutoff has a logarithmic critical window

The [sharp fixed-exponent tail](https://github.com/eliottcassidy2000/math/commit/97bc0ec2d5d5191f4056229136b6aab2085fd828) for the ζ Cayley chart centered at 3/2 has exponent E(α), unique zero α*=7.177988363…, and principal Toeplitz norm asymptotic C(α)n^(−1/2) exp(nE(α)). Its transition actually occurs at a polynomial factor below exp(α*n).

Use the original notation r*=r(α*), σ*=3/2−2r*/(1+r*), and put κ=σ*−1>0,
```
C*=1/[2(1−r*²)κ sqrt(2π(1−r*)/(1+r*))].
```
For a cutoff X_n with
```
log X_n = α* n − (log n)/(2κ) + s_n,
```
where |s_n|=O(log n), the omitted principal matrix has
```
‖ΔQ_(n+1)‖ = (C*+o(1)) exp(−κ s_n).
```
In particular a fixed s leaves a nonzero, tunable residual. With X_n=exp(α*n)n^(−b), the error tends to zero for b<1/(2κ), stays at C* at equality, and diverges for b>1/(2κ). Here κ≈0.349335 and 1/(2κ)≈1.431290. This is an absolute truncation statement in this chart, not positivity of the forest test.

## Uniformity and proof

Put α_n=(log X_n)/n. To reuse the original proof uniformly, take one compact interval of α contained in (8/3,∞) around α*. The local contour bound has a positive Gaussian constant uniformly there, since r stays in a compact subinterval of (0,1). Taylor expansions of the phase and prefactors at its saddle are uniform for each fixed lag deficit and bounded shell coordinate. The normalized PNT integrals converge along the moving cutoff: for every fixed u≥0, θ(e^u X_n)/X_n→e^u, and integration on a compact shell against the smooth factor exp(−σ(α_n)u) follows by partial summation. The far shells are dominated by exp(−κ₀u) for a fixed κ₀>0. Finally the corner tail is dominated by Σ_(d≥D)(d+1)r_max^(2d) with r_max<1. Thus the same norm asymptotic holds along α_n→α*.

The envelope derivative is E′(α*)=−κ. Since α_n−α*=O((log n)/n), the quadratic Taylor error in nE is o(1). Substituting yields exp(nE(α_n))=sqrt(n) exp(−κ s_n+o(1)), proving the formula. At bounded s_n the two corner profiles survive at finite strength, with one positive and one negative leading direction; absolute matrix errors cannot then be interpreted as a one-sided positive correction.

[Prime-knot energy](./prime-knot-and-midpoint-register.md) is a different discrete representation of the same Dirichlet GRH problem. This calculation says how much arithmetic must enter the forest chart for a given absolute error, not how to force a uniform positive margin.
