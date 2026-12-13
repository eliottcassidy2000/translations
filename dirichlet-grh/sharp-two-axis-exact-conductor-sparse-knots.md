# Sharp exact-conductor knot weights on two odd prime-power axes

**Atlas links:** [Riemann hypotheses](https://github.com/eliottcassidy2000/each-problem/tree/main/riemann-hypotheses) · [marked triangle residue reads](triangle-circulation.md) · [exact-conductor one-sided knots](https://github.com/eliottcassidy2000/abstract-structures/blob/147ee3e7ff8162b8106e2f5d90727907f4490120/dirichlet-grh/exact-conductor-positive-prime-knots.md). The result is a sharp cost theorem for weighted linear observers, not a proof of an arithmetic bound.

Let m=p^a s^b with distinct odd primes and a,b>=2. Among real weights on reduced residue classes with positive Fourier coefficient on every primitive character and zero coefficient on every proper-conductor character, the simultaneous minima (positive classes, total nonzero classes) are **(3,7)** if {p,s}={3,5}, and **(5,9)** otherwise. The older [paired-generator product](https://github.com/eliottcassidy2000/math/blob/6622ad017f4114cbd00d5559854fc6de68f2db85/05-knowledge/results/grh_sparse_integer_positive_primitive_conductor_probe_20261210.md) attains (5,9); the new 3-by-3 table improves it at one prime pair only.

At m=225, use weights +2 on 1, +1 on 31 and 196, and −1 on 46, 76, 151 and 181. All other weights vanish. The positive classes are 3/120=1/40 of the reduced classes. The exact-conductor lower test can therefore use only these positive-weight prime arrivals (and even square ranks among them). The Mellin no-cancellation argument needs strictly positive primitive coefficients, not equal ones. Every proper conductor stays absent, including the principal one. These weights are a linear combination of the marked residue counts in the triangle read.

## Reduce to the two kernels

The final local reduction kernels under CRT are K=C_p×C_s. Restrict a candidate to this identity block. Its Fourier coefficients on K are sums of the coefficients of the characters extending that character of K, up to a common positive normalization. Both local coordinates nontrivial means all extensions are primitive; otherwise none are. Thus restriction stays admissible, and cannot increase support. Conversely extending an admissible weight on K by zero preserves admissibility. The optimization can be done on K.

The weight is invariant under simultaneous inversion because its Fourier coefficients are real. Also W(0,0)>0 because their sum is positive, and every row and column has zero sum by Fourier vanishing on axis characters. There are at least three active rows and three active columns: the active coordinate sets contain zero, are invariant under negation, and cannot be singletons by the line sums. The number of positives and the total support are odd because only the origin is fixed by negation.

## When three positive cells can work

Three positives means exactly three active rows and columns, one positive per line. Write their coordinates as 0,x,−x and 0,y,−y, orienting y so that the positives are on the diagonal. Inversion and the zero line sums force
```
 A      −A/2   −A/2
 −A/2    B      C
 −A/2    C      B
```
where A,B>0, C<=0 and A=2(B+C). At nonzero frequencies with angles alpha=2πi/p and beta=2πj/s the Fourier read is
```
A(1−cos alpha)(1−cos beta) − 2(B−C) sin alpha sin beta .
```
Dividing by the cosine defects and maximizing the product of the cotangents shows that strict positivity is equivalent to
```
[2(B−C)/A] cot(π/p) cot(π/s) < 1.
```
The prefactor is at least one. If both primes are at least five, each cotangent exceeds one. If p=3, the inequality without the prefactor is equivalent to s<6. Hence the only case is 3,5. Taking (A,B,C)=(2,1,0) attains it; using kernel generators 4 mod 9 and 6 mod 25 gives the displayed mod-225 table.

At least seven support cells are always needed: three active rows each with both signs and odd total support. When three positives are impossible, there are at least five. Seven total would then leave at most two negatives, too few to put one in every active row. So there are at least nine cells. The tensor product of (+2 at the origin, −1 at each of two opposite generator steps) on the two axes has five positives, nine total, and Fourier factors 2−2cos(angle), strictly positive at nonzero frequencies. This proves both minima. No optimality is asserted for nonlinear observers or for other prime-power patterns.
