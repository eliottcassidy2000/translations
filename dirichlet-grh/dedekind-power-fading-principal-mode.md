# How much principal information survives a power-fading weight?

The [inverse-log single-stream criterion](https://github.com/eliottcassidy2000/math/commit/63e6bee4bcef96780dd6ed45d33d16877fa3b479) preserves full Dedekind RH. Replacing the inverse logarithm by a power produces an exact, weaker zero-free criterion. Fix a nontrivial Galois extension L/Q of degree n and 0<δ<1/2. On good primes write D_r(X)=nθ_split(X)−θ_all(X) and D_s(X)=θ_split(X)−X/n. Then the lower bound
```
D_r(P)+P^(−δ)D_s(P) ≥ −C sqrt(P) log²(2P)
```
at sufficiently large completely split primes P is equivalent to **both**:
1. RH for the entire relative quotient ζ_L/ζ;
2. no nontrivial zero of ζ_L with Re(s)>1/2+δ.

Equivalently in (2) one may test ζ instead, because the relative quotient satisfies (1). The power-fading coefficient therefore gives an exact adjustable resolution in the principal direction, not a full RH equivalence for a single fixed δ. A sequence δ→0 of such bounds (constants may depend on δ) recovers full Dedekind RH.

## The signed knot logic is unchanged, but poles move instead of changing order

Between split arrivals, D_r is nonincreasing. The other term is X^(−δ)θ_split(X)−X^(1−δ)/n, also nonincreasing there. The next-split-knot argument plus qualitative Chebotarev extends the lower bound to real X.

With R,S denoting the respective Mellin transforms, the new transform is R(s)+S(s+δ), not a derivative combination. In the half-plane Re(s)>1/2 its only potential poles, after main terms are removed, are at relative zeros ρ and shifted closure zeros ρ−δ. At a collision at s=s₀ the residues are negative multiples of 1/s₀ and 1/(s₀+δ), respectively, because each denominator is the actual zero location of its L-function. Both have strictly positive real part before negation, so the residues cannot cancel. In particular every real pole has strictly negative residue. Adding the Mellin-holomorphic error majorant and applying the one-sided Landau argument therefore excludes all poles in Re(s)>1/2, giving both assertions including the boundary stated.

Conversely, RH for the relative quotient gives D_r=O_L(sqrt(X)log²(2X)) by the fixed-field explicit formula and nonnegative relative zero multiplicities. The closure zero-free bound gives D_s=O_L(X^(1/2+δ)log²(2X)) by the same truncated explicit formula, bounding X^Re(ρ) at the stated line. Prime powers cost O_L(sqrt(X)log²(2X)) in either register. Multiplication by X^(−δ) returns the desired common error. This is an exact translation of a one-sided analytic condition, not a proof of that condition for any field.