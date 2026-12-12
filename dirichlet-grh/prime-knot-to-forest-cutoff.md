# Prime knots to finite phase-forest signs

[Prime-knot residue formulation](triangle-circulation.md) · [Toeplitz/forest representation](phase-marked-forests.md) · [Quantitative proof](https://github.com/eliottcassidy2000/math/commit/388dab027b5faf5b305f464372a4d19c0b7bd0be)

The full prime-knot data gives the Cayley–Laguerre coefficient at every lag. At matrix order n+1 and Cayley center 3/2, prime powers through exp(αn) give a rigorously controlled tail for α>8/3; its sharp ζ threshold is α*=7.177988363…. The leading missing matrix has two opposite-corner rank-one blocks. Above threshold (or at equality, at rate n^−1/2) the operator-norm error tends to zero. A certified minimum eigenvalue greater than the computed tail envelope therefore certifies one finite forest sign.

Changing the Cayley center to 1/2+λ moves the threshold to α*(λ)~2/λ. This is **not** a proof shortcut: every fixed order becomes positive as λ→∞, regardless of the zero locations, because its archimedean diagonal grows like (log λ)/2 while fixed off-diagonal coefficients remain bounded. Keep one center for all orders, or explicitly quantify the changing detector. The translation does not furnish the required all-order margins from primes.
