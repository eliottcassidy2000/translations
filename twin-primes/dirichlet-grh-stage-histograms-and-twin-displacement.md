# Dirichlet GRH-style residue discrepancy → twin-prime displacement? A precise obstruction

**Folders:** [riemann-hypotheses](https://github.com/eliottcassidy2000/each-problem/tree/main/riemann-hypotheses) and [twin-primes](https://github.com/eliottcassidy2000/each-problem/tree/main/twin-primes).

**What is preserved.** On the actual primes, all fixed-modulus residue discrepancy bounds of order X^(1/2+epsilon), including the total count, are equivalent to Dirichlet GRH. The comparison of two marked pair blocks in an ordinary odd regular tournament reads the corresponding prefix discrepancy with error below one count from flooring. This is a representation, not a cancellation argument.

**What is lost.** In a sequence of common stages, take exactly m marks in each unit class of a slowly growing common modulus L divisible by 6. Such histograms admit *every* twin count between zero and m times the number of admissible (a,a+2) residue pairs, stage by stage. The pairs of residues form a matching by reduction mod 3; forced twins plus greedy completion realize the whole interval. With cumulative rounding on stages of length about log² X, all the tapes have O_q(log X) prefix discrepancies at each fixed modulus, yet one has no twins and another has at least X/(log X)^(1+o(1)) twins. Stage histograms agree exactly. The two tapes can also be encoded in odd regular tournament towers differing on a vanishing fraction of arcs.

**Direction.** This rules out extracting a twin theorem from the first-order *bounds* alone on artificial tapes; it is not independence for actual primes. Exact marked readings at every prefix would recover the tape, so the obstruction is not to that stronger input. The missing witness in the coarser comparison is the actual displacement-two joint count, not a refinement of one-point error norms.

[Full proof and replay](https://github.com/eliottcassidy2000/math/blob/main/research/dirichlet-grh-twin-displacement-exact-stage-separation.md). See also the earlier [marked edit and sparse-gap construction](../dirichlet-grh/marked-edit-distance-and-twin-prime-gap.md).
