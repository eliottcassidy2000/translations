# A discrete GRH triangle register: prime knots and the marked gaps

This refines the [triangle-energy equivalence](./triangle-circulation.md). It translates the continuous cutoff into a discrete arithmetic register and separates the nonprincipal residue geometry from the principal gap defect. No assumption about a bound on prime gaps is needed for the sampling equivalences.

Fix q. Use unnormalized masses B_r(X)=∑_(p≤X,p≡r mod q)(X−p)log p, with T=∑_r B_r, and set b_r=B_r−T/g. On each gap [p,p′] between successive primes, all B_r are affine: the newly included endpoint term starts at zero. Thus the centered vector b is affine and its squared norm is convex. For q fixed, GRH for **all nonprincipal characters modulo q** is equivalent to the bound ‖b(p)‖²=O_(q,ε)(p^(3+ε)) at prime knots alone. Interpolate between neighboring knots, using Bertrand's postulate to compare p′ and p. The normalization back to the smoothed triangle energy is division by X². No interior sample is needed for this part.

For the principal part define D(X)=T(X)−X²/2. With X=(1−t)p+tp′ and h=p′−p, there is an exact identity:
```
D(X)=(1−t)D(p)+tD(p′)+t(1−t)h²/2.
```
The positive term is the missing gap register. At the midpoint it is h²/8. Consequently the following are equivalent, at each fixed modulus:
1. Dirichlet GRH at q, including the principal mode.
2. The triangle-energy bound holds at every prime knot and the midpoint of every prime gap.
3. The triangle-energy bound holds at every prime knot and, for every ε>0, h=O_ε(p^(3/4+ε)).

For (2) ⇒ (3), the midpoint identity bounds h² by the errors at the endpoints and midpoint. For (3) ⇒ (1), interpolate by the identity and the affine nonprincipal bound. Necessity of each discrete condition under GRH follows from the full continuous energy bound, including the same midpoint identity. This identifies the exact exponent the gap register must pay for this interpolation; it does not claim that a separate gap bound is logically necessary if one can extract it directly from prime-knot estimates.

## One-sided principal variant

At every sufficiently large real X, the lower bound D(X)≥−C X^(3/2+ε) follows already from that same lower bound at the prime knots, because the gap term is nonnegative. No upper principal bound follows by this convexity argument. In the nonprincipal sector closed comparisons are enough; in the principal sector an upper interior surplus must also be controlled. This pinpoints why simply invoking the endpoint test from a different prime-area filter can miss information.

An arc choice in the weighted tournament does not create the midpoint defect. It arises from subtracting the principal quadratic main term *after* the two shore data have been identified. The two equivalent registers are therefore: all knot comparisons plus one principal midpoint per gap, or all knot comparisons plus the gap length itself.


## A mixed-sign register removes the midpoint altogether

There is *also* an equivalent test with no independent gap hypothesis if we change the principal inequality rather than insist on a two-sided estimate. At all prime knots p, require, for every ε>0,

    ‖b(p)‖² = O_(q,ε)(p^(3+ε)),
    D(p) ≥ −C_(q,ε) p^(3/2+ε).

These two assertions together are equivalent to Dirichlet GRH at q. Necessity follows from GRH as above. The centered interpolation proves the nonprincipal part. For the principal part the sign of the gap term passes the lower bound to all real X; adding prime powers only increases T. Equivalently, the full smoothed von Mangoldt error
```
F(X)=Σ_(n≤X) Λ(n)(1−n/X)−X/2
```
is bounded below by −C X^(1/2+ε). Prime powers at primes dividing q may safely be restored (their total contribution is bounded for fixed q by O_q(log X)); alternatively simply add all prime powers and the omitted prime terms, which are nonnegative.

Here is why this lower bound suffices for ζ, rather than only weakening the target. Fix 0<ε<1/2 and β=1/2+ε. The Mellin integral of the eventually nonnegative function F(X)+C X^β, started after its sign bound takes effect, continues meromorphically by the prime-power identity, with possible poles at zeros of ζ, at β, and at the elementary denominator poles. At the real point 1 the pole of −ζ′/ζ cancels the subtracted main term. There are no real zeros in (β,1): the alternating zeta series is positive there, and its multiplier 1−2^(1−s) is negative. Hence the continued integral has no real singularity on (β,∞). The [Landau one-sided Mellin principle](https://www.math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/zeta-paper_v2.pdf) forces its abscissa of convergence to be at most β; otherwise it would be singular there on the real axis. The original integral is then holomorphic on Re(s)>β, excluding every zero of ζ in that half-plane. Let ε decrease to zero and use the functional equation. This step does not assume the claimed RH proof in that source; it uses the classical one-sided principle also formulated there.

The distinction is operational: attempting to interpolate two-sided error needs an interior surplus or gap bound; asking only for the sign needed by the Mellin argument makes *every* interior gap surplus helpful. Thus a complete fixed-modulus test uses prime knots only, with a signed principal lower bound and a two-sided nonprincipal energy budget.
