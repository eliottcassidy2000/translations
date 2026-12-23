# Translation: two-apex cycle comb → overlapping binary series

[Archived formula](https://github.com/eliottcassidy2000/math/blob/b950ae89a13d8ea1d4f77c630485689c6e1dfcfc/session213/cycle-to-path/PROOF.md) and [limit theorem](https://github.com/eliottcassidy2000/each-problem/commit/6e52fb8f26b9f472e5f1bf25f22378c6722fa692).

* Bit epsilon_i at distance j from high end contributes 4/3*(2/3)^j to normalized linear H.
* A low/high pair at depths a,b contributes 2/9*(2/3)^(a+b) to the negative normalized pair term. The omitted triangle of the product is O(m(2/3)^m).
* Hence two registers U_m,V_m=(1/3) sums of (2/3)^j bits, read at opposite ends. H/3^m=2U_m(2−V_m)+uniform error O(m(2/3)^m).
* Uniform marked addresses give independent infinite registers in the limit. Tail exponent at zero is beta=log2/log(3/2), at four 2 beta because both endpoint constraints must pass.

Preserved: total Hamilton count to uniform normalized error, marked address distribution, limiting support and all fixed moments. Lost: exact integer occupancy, fine code collisions, and tournament isomorphism information. Do not treat this as a density theorem for distinct values or for prime counts.