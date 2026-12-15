# Integral precision of two colliding Hasse packets

The [Ferrers–Newton rank calculation](https://github.com/eliottcassidy2000/absolute-shtuka/blob/bfc7ad1f38045594ec91cdf5cd5a847f7bcc51e4/sources/heraclitus-project11-ferrers-confluent-rank-and-diagonal-charts-20261215.md) gives rank and kernel over a field for an ordered packet. At finite p-adic precision the diagonal alone does not give the Smith exponents. The [residue-tree precision card](https://github.com/eliottcassidy2000/abstract-structures/blob/main/concepts/residue-tree-precision/README.md) distinguishes those exponents from determinant volume. The [contemporaneous large-prime result](https://github.com/eliottcassidy2000/math/blob/05b861461f2a0b8e4a1f34129a5861aa4d5b1cda/research/confluent-ferrers-two-mark-integral-precision.md) gives the uncorrected steps. Here is a closed integral formula for the two-node case away from shallow small-prime exceptions, plus a precise counterexample to extending it.

Take Hasse orders 0,…,a−1 at 0 and 0,…,b−1 at h≠0, on polynomials of degree <a+b over Z_p. The translation by the first center and exchange of the two centers are integral, so assume a≥b. Put ν=v_p(h)≥0. The first a conditions on coefficients give a unit identity block. After its elimination the remaining map has the same Smith form as multiplication by (h+t)^a on Z_p[t]/(t^b): the Taylor coefficients of the polynomial factor multiplying x^a before and after shift are related by a unimodular matrix.

Index the remaining b×b matrix by 0≤i,j<b. Its entries are
```
T_ij = binom(a,i−j) h^(a−i+j)  if i≥j, and 0 otherwise.
```

## Deep collision or large prime: a closed formula

For 1≤k≤b let L=b−k and
```
D_k = product over j=0,…,k−1 of (a+j)! j! / [(L+j)! (a−L+j)!].
```
Set Δ_0=0. If ν≥v_p(D_k), the valuation of the k-th determinantal divisor of T is exactly
```
Δ_k = k(a−b+k)ν + v_p(D_k).
```
When this depth bound holds at every k, the remaining Smith exponents are Δ_k−Δ_(k−1). In particular for p>a+b−1 no depth restriction is needed, and the exponents are (a−b+1)ν,(a−b+3)ν,…,(a+b−1)ν. At ν=0 all exponents are zero directly from the determinant, irrespective of the sufficient depth condition.

**Proof.** For any row and column sets I,J of size k, every nonzero term in its minor has the same exponent of h, namely ka+ΣJ−ΣI. This exponent is smallest at the bottom k rows and leftmost k columns, where it is k(a−b+k); any other minor has exponent at least one larger. The integer determinant left at the minimizing minor is det[binom(a,L+i−j)]_(0≤i,j<k)=D_k. For a direct proof of the product, apply determinant condensation to the adjacent minors: D_k(L)D_(k−2)(L)=D_(k−1)(L)^2−D_(k−1)(L−1)D_(k−1)(L+1). The k=1 formula is the binomial coefficient, the matrices at L=0,a are triangular with unit diagonal, and substituting the displayed factorial product verifies the recurrence. The depth bound ensures that any other minor's extra power of h costs at least v_p(D_k). Thus the minimizing minor attains the lower bound for all minor valuations.

At shallow small primes the smallest power of h need not give the smallest valuation. For a=4,b=2,p=2,h=2, the matrix has diagonal 16 and subdiagonal 32. The bottom-left entry has valuation 5; the two diagonal entries have valuation 4. The two remaining Smith exponents are (4,4), not the values obtained by reading off successive bottom-left minors. Thus the field-rank theorem does not decide integral read precision even for two nodes.

## Multi-axis and punctured banks

For a **full Cartesian product** of these packets with the matching rectangular monomial menu, their Smith exponents add across axes, since the matrix and the invertible basis changes tensor. An exponent d contributes max(s−d,0) digits modulo p^s. This gives exact joint precision, not just independent scalar ranks. For the square punctured Ferrers packet U=D, the integral Newton matrix is still triangular and its determinant valuation is the sum of the valuations of its named collision products. That is only a volume statement: it does not permit using tensor Smith bases on an arbitrary Ferrers truncation. Example: take a=b=2 at h=4 over Z_2, ordered as (0,0,4,4). The integral Newton diagonal has valuations (0,0,4,4), but the actual Smith exponents are (0,0,3,5), from the entry 2h=8 in the remaining block. No p-adic comparison frame in the released source is inferred from this finite calculation.

Exact replay: all bottom-left determinants and all competing minors were enumerated for a≤8, b≤min(a,6), p in {2,3,5,7,11}, and ν from 1 to 4. The formula agreed in all 1,890 cases meeting the depth bound out of 1,960 tested (a,b,k,p,ν); the a=4 shallow failure was detected. To reproduce, for each k enumerate all I,J, compute the integer binomial determinant by fraction-free elimination, and minimize (ka+ΣJ−ΣI)ν plus the determinant's p-adic valuation, ignoring zero determinants.
