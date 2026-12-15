# Project 11: exact first-stage evaluation in the relation-free chart

The [common-menu construction](https://github.com/eliottcassidy2000/translations/blob/2e50a55acdac03bde7301f99008c1f5214942382/sources/project11-first-fresh-finite-prime-common-monomial-menu.md) assembles the first fresh-stage equations but does not bound the visible error. The [marked observable precision formula](https://github.com/eliottcassidy2000/absolute-shtuka/blob/fc17d8586341b020e0b0aeb2bda0b8c34992f142/notes/project11-observable-kernel-precision.md) applies to a specified integral presentation. Here the first stage **without relations** can instead be decided directly, by an ordinary-polynomial LCM, with no extra Witt guard digits.

## Which scalar is actually observed?

[PrimeSelectionBound](https://github.com/1337isnot1337/alpoge-lean-deobfuscated/blob/efefbbd2a8412928ebe6e649964f1e05a4f5bcb9/Integration/Vanishing.lean#L129-L151) tests the scalar value of each final Witt-coordinate polynomial at the integer Witt point, in the residue coefficient field. The coordinates specifying that point are Witt digits; that does **not** turn the polynomial's output into a mod-p^n scalar. [evalWitt](https://github.com/1337isnot1337/alpoge-lean-deobfuscated/blob/efefbbd2a8412928ebe6e649964f1e05a4f5bcb9/Integration/WittCoordinates.lean#L84-L91) substitutes each digit into its named polynomial variable. Thus extra digits of a hypothetical integral presentation cannot be counted as information already supplied by the source test.

## Exact LCM test

Use the rational first stage at depth n≥1, with no relation generators and hence no old stage. Fix p and put e=p^(n−1). Let L_p be an ordinary-polynomial least common multiple of the nonzero reductions of u_f^g_f over F_p. As in the source, g_f=0 means the polynomial 1, even if u_f reduces to zero. If a required factor with g_f>0 is identically zero modulo p, the stage is zero, so suppose otherwise.

By the [source formula for the Frobenius lift](https://github.com/1337isnot1337/alpoge-lean-deobfuscated/blob/efefbbd2a8412928ebe6e649964f1e05a4f5bcb9/Edition/P/Arithmetic/F/FrobeniusLiftWeights.lean#L38-L53), the ambient factor is u_f(X_(i,0))^(e g_f): integer coefficients reduce to F_p, so exponent substitution is Frobenius powering. The ambient least common multiple is ℓ=L_p(X_(i,0))^e, even after adjoining the higher Witt variables and extending the residue field. For nonnegative weights w, write d_w for the maximum weight of the support of an ordinary polynomial.

**The complete first stage is**
```
ℓ · span { Witt monomial m :
   weight_1(m) ≤ k − d_1(L_p),
   weight_τ(m) ≤ γ − d_τ(L_p) }.
```
Indeed a fresh element divisible by all factors is ℓ times some H. Weighted degrees add in a polynomial ring over a field because the top weighted parts have nonzero product; the normalized Witt weight makes d_w(ℓ)=d_w(L_p). Thus the two fresh-output cuts give exactly the displayed two cuts on H. The multiplier for factor f has degree d_1(G)−d_1(U_f)≤k already, so the source's ordinary multiplier cut is automatic. This checks both directions and keeps the actual products rather than mixing their factors.

In particular **all first-stage polynomials evaluate to zero** if and only if at least one of the following holds:
- a required factor is identically zero modulo p;
- d_1(L_p)>k or d_τ(L_p)>γ (the stage is zero);
- L_p(z mod p)=0.

For the last statement, the level-zero digits of the integer Witt point are z mod p; if the two residual bounds are nonnegative then the constant multiplier is allowed, so ℓ itself tests necessity. Even though the space of residual multipliers may grow with the Witt depth, **its vanishing decision in this chart is independent of n**. This is a use of a dominant weight that respects the marked factor, in the sense of the [dominant-monomial register](https://github.com/eliottcassidy2000/abstract-structures/blob/main/concepts/dominant-monomial-squareclasses/README.md).

## A genuine rank jump that the scalar sees

Take one variable, k=10, τ=1/4, γ=3/8, no relation polynomials, and factors u_1=X and u_2=X+11 with exponents one. Choose a sufficiently large positive integer z not divisible by 11 and J=4 log(z+11). The two evaluated integers z,z+11 are coprime, and for z large enough the source height inequalities (including the margin γ+1/k) hold for any fixed Q and J₀. For every p>10 other than 11 the LCM has τ-degree 1/2 and the fresh stage is zero. At p=11 the factors coincide, the LCM has τ-degree 1/4, and ℓ evaluates to the nonzero residue z mod 11. The example works at every positive depth. So pairwise coprimality of the **integer factor values** does not prevent a modular polynomial collision or make that collision invisible to the actual scalar.

With relations, the equation uses their products in each factor membership and the LCM test can fail. With an old stage, that space also participates. The remaining issue is their marked effect on the specific evaluation, under the source's height constraints; this note is not a shortcut to prime selection or a geometric descent statement.
