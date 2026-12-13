# The 64-row additive seam needs at least 204 errors

In the additive address chart on F₂^e, write B for the number of pairs ij on which (l_i+l_j)(i+j) fails to equal one. The best known eight-fiber construction on 64 rows uses 224 errors. Every unrestricted assignment on 64 rows needs at least **204**. As a result the error fraction is at least **17/168** on every binary dimension e≥6, stronger than the earlier second-moment bound.

Use the [32-row minimum and optimal-half gluing theorem](https://github.com/eliottcassidy2000/math/commit/94ea61d69056a21195ae0c7bdd45b4941b417a42). If one 32-row affine hyperplane has 48 errors, the cross-cost lemma already gives 224 in the full board. Otherwise all hyperplanes have more than 48. In fact each has at least **50**: error totals on any affine d-flat are even for d≥2. The sum modulo two of the covector edge expressions on that flat is zero, since the coefficient tested by each l_i is the sum of all nonzero directions of the flat. Also binom(2^d,2) is even.

There are 126 affine hyperplanes on 64 rows. Every unordered pair lies in exactly 31 of them, one for each nonzero linear functional annihilating its direction. Hence
```
31 B ≥ 126·50 = 6300.
```
Rounding up gives 204. In higher dimension take a uniform random affine 6-flat. Its row maps restrict to valid arbitrary covectors on the flat's direction space, and every pair occurs with the same probability. Its expected error fraction is the parent fraction, so the lower bound persists by averaging.

The interval at 64 rows is thus 204–224, and sub-224 assignments must have every 32-row half at least two errors off its own optimum. This uses rigidity of one optimal half and a parity law on *every* half, rather than assuming any global symmetry or polynomial degree.
