# Dirichlet GRH from one lower test at identity-class primes

**Status: exact equivalence for fixed modulus, not a proof of the bound.** This follows the [prime-knot translation](https://github.com/eliottcassidy2000/translations/commit/0d083344adb4031113cd867396eb130023cfc936) but removes both the residue-contrast bank and the separate principal read. The sign and the choice of class 1 are essential to this reduction.

Fix q≥2 and g=φ(q). Write θ₁(x)=Σ_(p≤x, p≡1 mod q) log p, summing only primes. Then Dirichlet GRH for the characters modulo q is equivalent to:
```
θ₁(P) − P/g ≥ −C_q sqrt(P) log²(2P)
for all sufficiently large primes P≡1 mod q.
```
The same equivalence holds with log³, or more generally with an O_(q,ε)(P^(1/2+ε)) lower error for every ε>0. In the latter alternative it suffices to use 0<ε<1/2.

## Knot interpolation needs no separate gap estimate

GRH implies the asserted lower bound by the [fixed-modulus explicit formula](https://arxiv.org/abs/2301.13457); deleting proper prime powers costs O(sqrt(x) log²(2x)). For the reverse direction let P be the next prime of class 1 strictly greater than a given x (existence follows from Dirichlet's theorem). Then θ₁(x)=θ₁(P)−log P. The function
```
u/g − C_q sqrt(u) log²(2u) − log u
```
is eventually increasing, so the bound at P gives the same lower bound at x up to the extra −log x. No bound on the gap P−x is assumed. Adjoining positive prime-power contributions gives a lower bound for ψ₁(x)−x/g with the same order.

## Equal-sign residues make the one-sided test work

Write D(x)=ψ₁(x)−x/g and add a positive majorant B(x) of the allowed lower error so D+B is nonnegative beyond some X₀. For Re(s)>1, character orthogonality gives
```
∫₁^∞ D(x) x^(−s−1) dx
  = −1/(g s) Σ_(chi mod q) L'(s,chi)/L(s,chi) − 1/[g(s−1)].
```
At class 1 every character coefficient is +1. The main pole at s=1 cancels. At any real zero β>1/2 the pole residue of this expression is a **strictly negative real number**, a negative sum of multiplicities divided by gβ. Complex zeros cannot cancel across characters either, since each coincident zero contributes the same nonzero multiple of its multiplicity. Imprimitive Euler factors introduce no zeros in this region.

Apply the [nonnegative-transform form of Landau's lemma](https://math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/rh-outline.pdf#page=4) to the Mellin transform of D+B on [X₀,∞). The transform of B is holomorphic for Re(s)>1/2 (choose the polylogarithmic majorant above; for the every-ε variant, use a fixed ε below a hypothetical larger abscissa). Changing a finite initial interval adds an entire function. If the convergence abscissa were β>1/2, Landau requires a real singularity there. There is either no pole there, contradicting Landau, or there is a pole with strictly negative residue. The latter would make the Mellin integral tend to −∞ as real s↘β, contradicting nonnegativity. Thus the transform is holomorphic in Re(s)>1/2, and the uncancelled poles at off-line zeros are impossible. The functional equations for primitive characters then give GRH. This includes the ζ channel through the principal character. Dropping the sign or reading a general residue class would not justify the same pole-sign argument.

## One marked scalar in a regular unweighted tournament

Use the [regular operator-norm construction](regular-unweighted-tournament-operator-norm.md) with a single cell on each shore. At a class-1 prime P, choose M=ceil(sqrt(P) log³(2P)) and e=clip_[−M,M](round(θ₁(P)−P/g)). The paired tournament has 8M+1 vertices, and its two signed cell vectors have marked bilinear read 4e. The test is **4e>−4M** at all sufficiently late class-1 primes. The fixed-modulus GRH estimate implies it. Conversely it prevents lower clipping and implies θ₁(P)−P/g≥−M−O(1), enough by the log³ case above. A positive overflow is irrelevant, so the unmarked matrix norm and even the absolute value of this read are not the statistic in this representation.

The passage is reversible as an eventual assertion, not as recovery of the full residue vector at one height. The single read loses the other finite-height character data. Analytic positivity of the identity-class sum is what makes the reduced test sufficient. The remaining proof burden is exactly its eventual lower bound; neither tournament regularity nor the geometry of the paired marks establishes it.
