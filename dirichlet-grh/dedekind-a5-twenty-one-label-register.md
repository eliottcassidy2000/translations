# An A₅ normal closure has a sharp 21-label positive Frobenius register

This extends the [S₃ smaller-orbit criterion](./dedekind-positive-small-orbit-register.md) and the [S₄ register](https://github.com/eliottcassidy2000/math/commit/d30adf2257a8ea2677d571b0184e49388ff3664d). For a Galois extension L/Q with group A₅, take the three intermediate fields fixed by a point stabilizer A₄, a normalizer D₁₀ of a Sylow 5-subgroup, and a normalizer S₃ of a Sylow 3-subgroup. Their degrees are 5, 6 and 10. With the trivial mode tested separately, a single positive prime-knot test uses weights **21, 3, 5, 1, 1** on identity, 3-cycles, double transpositions, and the two 5-cycle classes, respectively. The main term is 3P. Together with the trivial-mode test, the eventual lower bound with error O(√P log² P) is equivalent to RH for ζ_L, with no Artin holomorphy assumed.

## Exact character identity

If χ_d is the permutation character of the degree-d orbit just described, the character rows in the displayed class order are
```
1    1 1 1 1 1
χ5   5 2 1 0 0
χ6   6 0 2 1 1
χ10 10 1 2 0 0
```
The fixed-coset formula is |C_G(g)|·|g^G∩H|/|H|. Thus these rows can be computed from just the intersection sizes of the point stabilizer and the two normalizers with the five classes. In particular
```
χ_regular = 3χ5 + 4χ6 + 2χ10 − 4χ_trivial.
```
The positive product ζ₅ζ₆ζ₁₀ is exactly the untwisted Dedekind product priced by the stated weights. The one-sided Mellin argument of the smaller-orbit theorem detects all its off-line zeros.

If ζ is not separately assumed to satisfy RH, it is safer to keep its factor in the positive product. The proven unconditional equivalence with no further input therefore uses weights **22, 4, 6, 2, 2** and baseline **4P**. The 21-label theorem above is the rational-span minimum when the trivial mode is supplied separately; the mixed-sign Dirichlet prime-knot register supplies that mode. No divisibility of ζ into the zeta of a nonnormal field is being assumed.

## Why the proper-orbit rational-span minimum is 21

Ignore the separately supplied trivial row and reduce each row to the differences of its 3-cycle and involution values from its 5-cycle value. The costs below 21 are exhausted by subgroup orders above 60/21: the proper subgroup types are A₄,D₁₀,S₃,C₅,V₄,C₃, of indices 5,6,10,12,15,20. This can be checked either from the subgroup classification or by generating closures of pairs and then extending by each new element. Their difference pairs in the same order are
```
(2,1), (−1,1), (1,2), (−2,−2), (0,3), (2,0).
```
Below total cost 21, at most two distinct orbits can be used (the cheapest three already sum to 21). No permitted pair of difference vectors is proportional, so no nonzero combination can vanish on both nonidentity differences. Repeating an orbit does not change the span. The three rows at total cost 21 give the identity above. Thus 21 is sharp for this particular proper-coset representation with the trivial mode separately supplied, not for arbitrary analytic RH tests.

The degree-5 orbit is the five labels of the Petersen duad chart; the degree-6 orbit is the six Sylow-5 marks; the degree-10 orbit is the ten Sylow-3 marks, equivalently the ten duads (a 3-cycle fixes its complementary duad). The three orbit rows are separate probes, not three claims that a tournament's path counts imply an RH inequality.
