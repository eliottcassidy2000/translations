# Project 11: a common finite-window menu for the first fresh stage

This answers the finite-window question prompted by the [post-factor kernel lift](https://github.com/eliottcassidy2000/math/blob/023e390d27c9fcdcf0ac384ed78ae1420624ad30/research/project11-post-factor-short-common-kernel-lift.md). For the **rational** first fresh stage, with the integer factors already fixed, one common finite monomial menu is sufficient, with each factor's membership coefficients kept separately. Even local rank variation can be handled by an explicitly padded CRT presentation. This is a finite-window interpolation construction, **not** a single intrinsic Witt presentation over all primes or a proof of uniform prime selection.

## What the source actually tests

In [Integration/Vanishing.lean](https://github.com/1337isnot1337/alpoge-lean-deobfuscated/blob/efefbbd2a8412928ebe6e649964f1e05a4f5bcb9/Integration/Vanishing.lean#L117-L151), stage zero is bottom. For stage one there is no old term. For each prime p, let E_p be the two upper cuts on the fresh output G; let M_p be the cut of multiplier monomials of weight at most k; and let R_p be the monomials of relation-input weight between 1 and k. A presentation with explicit witnesses is
```
G = Σ_(b in M_p) a_(f,b) U_f b
    + Σ_(c in R_p,b in M_p) d_(f,c,b) c(ρ_Witt) b       for every f,
G in E_p.
```
The separate rows for each f enforce the **same G**, not equality of the coefficient lists. Multiplying generators first is valid: expanding the span and the product of submodules gives exactly these terms, even if the generating list is redundant. All coefficients lie in the prime field, since the source inputs are integer polynomials and Witt arithmetic is integral before reduction. The extension to its algebraic closure is scalar extension of this finite system.

## An actual uniform finite degree bound

Let P be the largest prime in the selected window, and use Witt coordinate variables X_(i,a), with 0≤a<n. The [source weight](https://github.com/1337isnot1337/alpoge-lean-deobfuscated/blob/efefbbd2a8412928ebe6e649964f1e05a4f5bcb9/Integration/WittCoordinates.lean#L49-L72) at depth n is **p^(a+1−n)**, not p^a. Consequently a weight-k monomial has ordinary degree at most kP^(n−1), and its unnormalized weighted degree (giving X_(i,a) weight p^a) is at most k p^(n−1).

For an integer polynomial ρ of ordinary degree ≤k, its universal Witt evaluation has coefficient a of unnormalized weighted degree ≤k p^a. Indeed the a-th ghost of ρ is an ordinary polynomial of degree ≤k in input ghosts of degree p^a. The relation between ghosts and coordinates then gives the same bound inductively for the Witt coefficient: subtract the earlier coordinates raised to the required powers and divide by p^a. The universal Witt coordinates are integral, so reduction cannot increase this bound. Substitution in a relation-input monomial of weight ≤k gives weighted degree at most k²p^(n−1).

The factor term U_f is the g_f-th power of the Frobenius lift of u_f. The [source lift on variables](https://github.com/1337isnot1337/alpoge-lean-deobfuscated/blob/efefbbd2a8412928ebe6e649964f1e05a4f5bcb9/Edition/P/Arithmetic/F/FrobeniusLiftWeights.lean#L38-L53) sends X_i to X_(i,0)^(p^(n−1)); hence degree ≤k²p^(n−1) when deg u_f,g_f≤k. Thus **ordinary degree ≤(k²+k)P^(n−1)** covers all the expanded product rows; degree ≤kP^(n−1) suffices for the fresh-output slot and for the monomial witness indices before substitution. One may instead use just the finite union of the supports actually occurring. At p, force output monomials outside E_p and inactive witness slots to have coefficient zero. Their coordinates stay in the common menu so the equation arrays have the same shape. This is why the prime-dependent upper cut is retained, not silently replaced by the union cut.

## A finite bank lift without an equal-rank premise on the raw matrices

Let A_p be the resulting augmented local equations, with its common output and factor-witness slots. Set r=max_p rank(A_p). Append r dummy rows and columns, and in the p-block put an identity of size r−rank(A_p) in the dummy block and zeros elsewhere. The projection of the padded kernel onto the original slots is **exactly** ker A_p, because the new equations and unknowns split off. Call the padded matrix B_p.

Factor B_p=U_p V_p over F_p through an r-dimensional image, with U_p injective and V_p surjective. Lift both rectangular factors simultaneously by entrywise CRT to integer U,V and put B=UV. This realizes each B_p and has rational rank exactly r: it has rank ≤r by construction and rank ≥r after reading any tested modular minor. There is no requirement that p exceed the number of primes in the bank. For a particularly simple kernel witness, choose local right inverses S_p of V_p and CRT-lift them to S. Then T=VS reduces to I at every tested prime, so Δ=det T is a simultaneous unit and
```
K = Δ I − S adj(T) V
```
has integral image in ker V=ker B and reduces to the identity on every local kernel. In particular one integral vector can lift a prescribed family of local output-and-witness tuples: pad by zero, choose one vector with the prescribed residues by CRT, and apply K. The same argument lifts kernels modulo higher powers for this **compiled B**, but does not assert B is the original prime-power source equation system.

## Exactly what is still missing

This construction introduces prime-window CRT coefficients, auxiliary pivots and, in general, coefficient heights depending on the product of the primes. It is a common presentation of the specified fibers, not a source-bounded transformation of the Witt polynomial system. A literal finite menu covering all primes cannot even contain the single factor X_(i,0)^(p^(n−1)) for unbounded p and n>1. What remains is a bounded or functorial cross-prime substitution, with the source's cut estimates and lowering maps, not simply lifting each fiber of a finite bank.

The archive's [marked-lattice register](https://github.com/eliottcassidy2000/abstract-structures/blob/main/concepts/marked-integral-lattice/README.md) separates a marked lift from a numerical rank profile. This is the former after finite-bank compilation, not geometric Frobenius descent, a repeated Lean build, or a new abc proof.
