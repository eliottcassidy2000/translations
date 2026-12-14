# Saturated Pascal reports → simplex incidence erasure code

Start with the marked 35-lane calibration at prime 84,047. Raw lane parities b and disjoint output bucket parities z are related by the invertible restricted Pascal matrix b=Zz. The measured value z=1 is exactly the point at which the compatible minimum weight is 35.

Encode b as (b,Pb), where each check row of P is incidence with one label of a simplex. Six labels use all edges and triangular faces as data positions; seven labels use all triangular faces. Erasure decoding solves the equations in the missing coordinates using [P|I]. Then apply Z^-1 to recover z. Conversely, retaining the 35-payment guarantee forces this decoding to return a unique b: any nonzero kernel yields an alternative bucket parity, realized by a completion lighter than 35.

The link is exact for independent report erasures and a fixed meet-closed read set. It does not carry physical prime-input outages to independent output erasures, and it does not recover any within-bucket choices. Report optima (36,41,42) and fan-in 15 for the last two are transport results, not raw-lane counts.

[Pinned proof and replay](https://github.com/eliottcassidy2000/math/blob/5227ac81e44399b0048ea3929d495410b5022853/research/heraclitus_gilbreath_pascal_simplex_mixed_parity_erasure_frontier_20261214.md).
