# Two sparse endpoints for the A₅ relative RH test

The [split-minus-involution test](https://github.com/eliottcassidy2000/math/commit/75db408e33270112b6739b27344174745ef943b6) has a companion that avoids involutions altogether. Let θ_j count good primes of Frobenius order j with weight log p. Each fixed λ in [1,2] gives an equivalent lower test for RH of ζ_L/ζ:
```
(10+5λ) θ₁(P) − (2−λ) θ₂(P) − (λ−1) θ₃(P)
    ≥ −C_(L,λ) sqrt(P) log²(2P)
```
at every sufficiently large completely split prime P. In particular, the new endpoint λ=2 is **20θ₁−θ₃**. It skips both the involutions and the 5-cycles, although 3-cycle primes must be counted. It checks the same split knots as the 15θ₁−θ₂ endpoint. Neither test includes RH for ζ itself.

## Why this entire interval works

Use the same independent entire packets H=Ind_(S₃)^G(sign), W=Ind_(A₄)^G(ψ), and the two entire identities from the earlier test. Those identities make relative RH equivalent to the absence of off-line zeros of both H and W. The character rows on orders 1,2,3,5 are H=(10,−2,1,0) and W=(5,1,−1,0). Any positive combination of their logarithmic derivatives has residue −(m_H+λ m_W) at a common candidate zero; the multiplicities are nonnegative and cannot cancel. This works for real λ, without asking for a single meromorphic L-function raised to a nonintegral power. The lower-bound Landau proof is otherwise unchanged: only split primes have positive jumps and qualitative Chebotarev makes the next split prime O(X). Conversely the ordinary fixed-field Hecke explicit formula under relative RH gives the bounds.

## Why the two endpoints exhaust this split-knot construction

The most general nonnegative sum of the available packets H, U (the degree-three pair induced from D₁₀), and W is aH+bU+cW, a,b,c≥0. On order-five elements its value is b. Thus if split primes must be the only possible positive class, b=0. On order two the value is c−2a and on order three it is a−c, so a≤c≤2a. With a>0 these are exactly the displayed convex cone and no third ray is available. The same obstruction holds if the entire I packet from the earlier proof is added: I=2H+4W. In particular within this packet cone it is impossible to omit both order two and order three and keep a nonzero principal-free comparison. This is a limitation of the specified positive-packet cone, not a universal lower bound for analytic criteria.

This translates the triangle gluing idea into a literal switch of negative classes: the shared principal-free return is retained, and one changes which off-diagonal contact is charged. No arithmetic inequality has been proved here.