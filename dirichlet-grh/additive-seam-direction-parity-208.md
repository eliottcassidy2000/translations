# Directional parity raises the 64-row lower bound to 208

Start with the [204-error hyperplane lower bound](./additive-seam-sixty-four-lower-bound.md). In a 64-row additive seam with fewer than 224 errors, let B be the total and write 100+2E_a for the sum of the internal errors in the two halves of the nonzero linear functional a on F₂⁶. Each E_a is nonnegative because each 32-row half has at least 50 errors. Their total S=(31B−6300)/2. For a nonzero direction v, let D_v count erroneous unordered pairs with difference v, and put W(v)=Σ_(a(v)=1) E_a. Then
```
W(v)=8(B−200−D_v).
```
Indeed exactly the directions with a(v)=0 contribute to the internal error count for a; taking the binary Fourier transform of that identity and inverting gives the formula,  Also D_v mod 2 is a linear function of v: the sum over the 32 pairs in direction v of 1+(l_x+l_(x+v))(v) reduces to (Σ_x l_x)(v).

The total B is even by flat parity. For B=204, S=12. Each W(v) is a nonnegative multiple of 8 and at most S, so W(v) is zero or eight. Since Σ_v W(v)=32 S, there are exactly 48 odd quotients W(v)/8. But their parity equals D_v mod 2 by the displayed identity and B even. A linear form on 64 points has either zero or 32 odd values, not 48.

This excludes 204, establishing **B≥206**. As before, averaging all affine 6-flats transfers the ratio 206/2016 to every higher dimension. This improvement uses that a direction class sums all row covectors once, while the hyperplane argument alone treats those directions as independent.


## A divisible-code residual excludes 206 too

At B=206 the multiset of nonzero dual columns a, repeated E_a times, has length S=43. Its evaluation at v has weight W(v). The identity and the parity of D_v show W(v) ≡ 8L(v) mod 16 for one linear form L. If L≠0, append eight copies of that nonzero column L; if L=0, append nothing. This gives a binary linear evaluation code with all word weights divisible by 16, and with no zero coordinate column, of length either 51 or 43.

Neither length is possible, by a short residual argument. A code with no zero coordinate column of length n has mean word weight n/2, so has some word of weight at least n/2. Delete the support of a chosen word of weight w. For any word x, twice its remaining weight equals weight(x)+weight(x+chosen)−w, so the residual has divisibility half as large. Its retained columns are still nonzero.

At length 43 take a maximum word, necessarily 32, leaving length 11 at divisibility 8; there take weight 8, leaving length 3 at divisibility 4, impossible. At length 51 the maximum is 32 or 48. The latter leaves 3 at divisibility 8; the former leaves 19 at divisibility 8, where the maximum must be 16 and again leaves 3 at divisibility 4. All contradictions use only the displayed bound on mean weights and the residual identity. Hence the exact established bracket is **208–224**. The higher-dimensional error fraction is at least 208/2016=13/126 by averaging affine six-flats.


## The 216-error candidate must concentrate its excess

The [52-error half gap and divisible-length refinement](https://github.com/eliottcassidy2000/math/commit/cb03167a720000afbd8204cd76759b7b28aa6fe2) now give 216–224. At 216 put 104+2E_a for the two-half sum; then Σ E_a=72. The corresponding full-length 16-divisible binary evaluation code has length 72, or length 80 if eight copies of one column were appended to repair its directional parity.

Both cases force **some E_a≥3**. Thus any such candidate has a pair of halves with at least 110 internal errors, and one of those halves has at least 56. In particular a search allowing only 52 and 54 errors per half cannot produce the 216 candidate, even though divisibility permits its effective lengths.

Proof: for a multiset of nonzero column vectors with multiplicities m_a, evaluating at a uniform binary input gives word weight W with mean n/2 and variance Σ m_a²/4. Distinct column coordinates are pairwise independent because any two distinct nonzero binary vectors are linearly independent. If W is divisible by 16, then for consecutive allowed weights u,v enclosing the mean, (W−u)(W−v)≥0. Therefore Var(W)≥(n/2−u)(v−n/2). At length 72 use (u,v)=(32,48) to require Σ m_a²≥192. If each E_a≤2, the sum is at most 2·72=144. At length 80 the sum must be at least 256 by using the same u,v. If each E_a≤2, appending eight copies of column L adds only 16E_L+64≤96 to the sum, so it is at most 240. This contradiction holds without knowing the parity form L or the dimension of the resulting code.


## The zero word makes the 216 constraint stronger

In the variance argument, (W−32)(W−48) is zero at the two values bracketing the mean, but the zero evaluation input contributes 1536, with probability at least 1/64 because the code is evaluated on the six-dimensional dual. Therefore the multiplicity-square bound rises from 192 to 288 at length 72 and from 256 to 352 at length 80. If every E_a were at most three, the first square sum would be at most 216, and the second at most 216+16·3+64=328. Thus **some E_a is at least four**, so the two parallel 32-row halves in that direction have at least 112 errors between them. In particular a 216 candidate must have either a half with at least 58 errors or two opposite halves with at least 56 each. Since the total excess above 52 per half is 144, this concentration also forces at least 56 of the 126 halves to sit exactly at 52. The numerical bracket stays 216–224; this excludes additional distributions, not 216 itself.
