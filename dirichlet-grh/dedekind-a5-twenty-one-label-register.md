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