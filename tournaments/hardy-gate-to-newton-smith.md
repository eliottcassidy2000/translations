# Translation: Hamilton gate towers → integer Newton receivers

Source: [S210 archived gate](https://github.com/eliottcassidy2000/math/blob/259d6b2b5f60cb1da3c860cdfd80f24469364cd7/session210/graded-spectrum-gates/PROOF.md). Extension: [exact Smith proof](https://github.com/eliottcassidy2000/each-problem/commit/a679d5accb7b149a02b825040c97db20a588aa7f).

- Gate a->b->T->a becomes the difference operator L=x²+x(E-E^{-1}), where E shifts the argument up one.
- A nested H count becomes row evaluation L^r at x=1.
- Ordered-cover parity becomes the Newton basis x^e ∏(x²-i²).
- A first hit at argument j+1 contributes j!, the only all-upward shift path.
- The stencil gives (j+1)^(e-1)(2j+1)!; all subsequent paths preserve divisibility by the full Smith factor.
- Read modulo M: local coordinate image size M/gcd(M,D_j), kernel gcd(M,D_j). Odd-p rank min(d,(p-1)/2), dyadic rank min(d,1).

Preserved: actual counts of the nested gated tournaments and integer observation lattice. Lost: the distinction between tournament cores sharing the polynomial, plus all modular digits in the Smith kernel. Do not infer that every lattice vector is realizable. Vary the starting argument or gate geometry to test a stronger arithmetic receiver.