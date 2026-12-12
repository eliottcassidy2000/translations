# Dirichlet GRH ↔ arithmetic marks on one unweighted regular tournament tower

**From:** [each-problem/riemann-hypotheses](https://github.com/eliottcassidy2000/each-problem/tree/main/riemann-hypotheses).  
**To:** marked binary tournament towers; related to [each-problem/four-port-fan-decoding](https://github.com/eliottcassidy2000/each-problem/tree/main/four-port-fan-decoding).  
**Status:** exact two-way criterion for Dirichlet GRH, not a proof. Unlike the [weighted triangle-circulation translation](triangle-circulation.md), this is a bit representation on a fixed, unweighted, regular scaffold. It deliberately exposes the arithmetic information that would otherwise be silently stored in real edge weights.

## Source and analytic equivalence

Fix q, including q=1, and mark the unit residues a. For integer X≥2 let
    v_a(X) = round( Σ_(n≤X, n≡a mod q) Λ(n) − X/φ(q) ).
Rounding each coordinate by at most 1/2 is harmless for the following criterion. Dirichlet GRH is equivalent to, for every fixed q and ε>0,
    Σ_a v_a(X)^2 = O_(q,ε)(X^(1+ε)).
The total mass read is included; it is not projected away. By character orthogonality, the unrounded sum is 1/φ(q) times the sum of squared centered character Chebyshev sums over all characters modulo q. The standard GRH estimate for fixed primitive characters follows from the [Dirichlet explicit formula](https://projecteuclid.org/journals/illinois-journal-of-mathematics/volume-48/issue-2/Explicit-formulas-for-Dirichlet-and-Hecke-L-functions/10.1215/ijm/1258138394.pdf); imprimitive characters differ by powers of finitely many primes, costing O_q(log X). Conversely the squared bound gives each centered sum O_(q,ε)(X^(1/2+ε)); extending to real X only alters the centering by a bounded amount. Partial summation continues the pole-subtracted logarithmic derivative of each primitive L-function to Re(s)>1/2. There can be no zero there, and the functional equation handles the other half. This uses all integer heights, not merely one dyadic sequence, and it is not a conductor-uniform claim.

## Exact forward and reverse maps

Make one apex and an ordered bank of twin pairs (u⁺,u⁻). For each pair use the cycle apex→u⁺→u⁻→apex; between any two pairs orient the four edges as a directed 4-cycle, in the order
    older⁺ → newer⁺ → older⁻ → newer⁻ → older⁺.
Every completed pair adds one win and one loss at every old vertex. Thus every odd prefix is a regular unweighted tournament, with near-regular even prefixes. Reserve one early pair for every residue row. Then append one bit pair per row per digit layer. For a B-bit register the vertex count is 1+2φ(q)(B+1).

Encode each v_a in the unsigned B-bit digits of v_a+2^(B−1), choosing B large enough to fit. For each bit of row a, mark exactly one of the two vertices of its bit pair. The bit is 1 precisely when the fixed row vertex beats that marked endpoint. On the fixed scaffold it beats one of the two and loses to the other, so every binary word can be set, and every marked state decodes uniquely. The trivial Λ(n)≤log n bound makes B=O(log X) enough. The test is to read these φ(q) B comparisons and square the recovered signed row charges. Changes of height only alter the markers and the register length; the underlying tournament is the same prefix for all height inputs of that length.

A useful storage check: with a fixed scaffold and binary choice marks, gB bits are necessary to distinguish all 2^(gB) possible records. This construction uses exactly gB. It is a representation bound in this marking model, not a lower bound on the length of an algorithm that knows the prime generator.

## Loss and proof bottleneck

With powers of two retained, the binary chart and the integer row vector are isomorphic. Dropping even one marked bit permits different decoded records with the same other reads. Dropping **all** marks makes every representable record have the very same unmarked board, all degrees equal and the same unmarked spectrum. In particular ordinary regularity, unmarked spectrum and graph limits cannot enforce the arithmetic bound. The actual proof target remains the prime-generated evolution of the marks, i.e. cancellation in the residue sums. No arithmetic estimate is inferred merely from the regularity of the scaffold.
