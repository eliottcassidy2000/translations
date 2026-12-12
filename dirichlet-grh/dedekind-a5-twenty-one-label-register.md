# An A₅ normal closure has a sharp 23-label proper-coset Frobenius register

This extends the [S₃ smaller-orbit criterion](./dedekind-positive-small-orbit-register.md). For L/Q Galois with group A₅, take the intermediate fields fixed by a point stabilizer A₄, the normalizer D₁₀ of a Sylow 5-subgroup, and a Sylow 5-subgroup C₅ itself. Their degrees are 5, 6 and 12. With the ζ mode tested separately, the positive prime-knot register has weights **23,2,3,3,3** on identity, 3-cycles, double transpositions, and the two 5-cycle classes, respectively. Its baseline is 3P. Together with that ζ mode, the eventual lower bound with O(√P log²P) error is equivalent to RH for ζ_L, with no Artin holomorphy assumed. Adding a singleton to the positive register absorbs the ζ mode into the same lower test, with weights 24,3,4,4,4 and baseline 4P.

## Exact identity and minimum

Use the following table, in the class order above. The rows follow from the fixed-coset count |C_G(g)|·|g^G∩H|/|H|.
```
degree and subgroup     1  3  2  5a 5b
 1  A5                  1  1  1  1  1
 5  A4                  5  2  1  0  0
 6  D10                 6  0  2  1  1
10  S3                 10  1  2  0  0
12  C5                 12  0  0  2  2
15  V4                 15  0  3  0  0
20  C3                 20  2  0  0  0
30  C2                 30  0  2  0  0
60  trivial            60  0  0  0  0
```
In particular
```
χ_regular = 4χ5 + 2χ6 + 3χ12 − 8χ_trivial.
```
The positive product ζ₅ζ₆ζ₁₂ tests its constituent Dedekind zetas by the one-sided Mellin argument; the displayed character identity then transfers the zero-free region using the separate ζ mode. The reverse implication uses Aramata–Brauer as in the smaller-orbit criterion.

For the lower bound, subtract the 5-cycle value from the 3-cycle and involution values of each row. The resulting vectors at degrees 5,6,10,12,15,20 are (2,1),(−1,1),(1,2),(−2,−2),(0,3),(2,0). None is zero and no two are parallel, so one or two cannot span the regular vector even with the trivial row supplied. Repetition does not improve the span. The only triple costing less than 23 is 5,6,10, but it obeys χ5+χ6−χ10=χ_trivial and thus gives no larger span than two. Four distinct nontrivial orbits are already too costly. This proves minimum 23 in the proper-coset rational-span model with ζ supplied separately. If the trivial row must be a tested orbit and the proof still uses only the direct span criterion, the added singleton gives minimum 24: the 5,6,12 rows without it cannot span the regular character, by uniqueness of the nonidentity-difference relation and its nonzero value at the 5-cycle classes.

The misleading 21 is structurally meaningful: 5,6,10 are the three cheapest nontrivial views, and 10 is the Petersen duad chart, but that apparent third view is algebraically redundant. The missing independent row is degree 12. This is a minimum for the stated character criterion, not a claim about all possible RH tests.

## A two-orbit register can also skip the involutions

The [Aramata–Brauer improvement](https://github.com/eliottcassidy2000/math/commit/77fd0f2d2b331838f8439fa50fe7b86b373111fd) uses only A=L^A₄ and C=L^C₅. In the same class order its positive weights are (17,2,1,2,2). Subtract the trivial character once: the weights become **(16,1,0,1,1)**, baseline P. This omits every double-transposition prime, a Chebotarev density of 1/4. With exactly these weights, the one-sided square-root-times-log² prime-knot bound is still equivalent to RH for the closure, without separately testing ζ or assuming Artin holomorphy.

Indeed take Q=ζ_A ζ_C/ζ. Its centered prime-knot Mellin transform, up to terms holomorphic on Re(s)>1/2, is −Q′/(sQ)−1/(s−1). The nonnegative weights let us extend a lower bound from its supported prime knots to all x by using the next supported prime and subtracting its jump. At real s>1/2 the only possible remaining poles away from 1 have negative residue: ζ has no real zero there. Thus Landau's argument as in the [sparse three-orbit test](https://github.com/eliottcassidy2000/math/commit/70f89eb156531f4940e6bfa951ff42df2effa696) shows Q has neither zeros nor poles off the line in that half-plane.

At an alleged off-line zero, let a,c,b,z be the multiplicities for ζ_A, ζ_C, ζ_(L^D₁₀), ζ respectively. The quotient gives z=a+c, and Aramata–Brauer applied to C/L^D₁₀ gives b≤c. The displayed character identity above then gives multiplicity in ζ_L at most
```
4a+3c+2b−8z ≤ −4a−3c.
```
Since multiplicities are nonnegative, all are zero. Conversely RH for the closure gives RH for each field being subtracted or added, so the explicit formula gives the required lower bound.

This is a different sparsity trade from the 23-label register subtracting two to omit order-three primes (density 1/3). It keeps only two nontrivial orbit views, at the cost of checking a larger density of Frobenius knots. In this two-orbit unweighted stream, subtracting one is the largest constant subtraction consistent with nonnegative weights; it is not a lower bound for other registers. The direct-span minimum in the main text counts *all* nontrivial orbit rows needed in the span, whereas the 17-label argument derives one row's zero-free region by field containment and the 22-label positive-side identity permits additional unobserved terms with favorable signs.
