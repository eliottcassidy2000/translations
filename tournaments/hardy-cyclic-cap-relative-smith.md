# Translation: nested gates versus single cyclic caps

[Gate Smith proof S210](https://github.com/eliottcassidy2000/each-problem/commit/a679d5accb7b149a02b825040c97db20a588aa7f) and [cap relative Smith proof S215](https://github.com/eliottcassidy2000/each-problem/commit/f99b143162c6b03dcb813a09f3b6f742a5270a4e). Work in the common integral parity-Newton polynomial basis b_j.

* Polynomial evaluation content A_j=(j+1)^(e−1)(2j+1)!.
* Nested gate observation forces j successive upward shifts, content j!A_j.
* Single cyclic substitution with two arbitrary actual caps: nonzero kernel cell at k>=j+1 requires both cap cover indices >=j. Ordered cap allocations each contribute j!; content (j!)² A_j.
* Symmetric transitive caps attain exact diagonal; all larger/asymmetric single caps lie in the same row lattice. Relative quotient cap versus gate = direct sum Z/j!.

Rational recovery agrees; modular recovery differs at prime powers. The proof compares linear row lattices on the abstract lower parity polynomial, not every attainable physical core or multistage composition.