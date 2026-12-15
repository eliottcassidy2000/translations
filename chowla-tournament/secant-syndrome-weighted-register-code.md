# Rooted secant parity ↔ a short-register error code

[Proof and exact checks](https://github.com/eliottcassidy2000/math/blob/e5dfa2bb6d230e100098907a446be369553dfaae/research/heraclitus_secant_rooted_bank_raw_fault_weighted_register_code_20261215.md). Keep the named vertex order and view the unordered orientation changes as binary edge bits. Adjacent differences in each same-sum register turn a raw flip into at most two edges of the complement of the increment path. The rooted six-cycle bank reads the resulting cochain modulo cuts.

**Exact inverse up to whole registers.** With at most t raw flips and n≥4t+5, the difference of two contenders cannot give a nonzero cut: its increment weight is at most 4t, below the minimum cut. It follows that the rooted bank identifies the fault word up to unions of entire short registers. A trusted linear check on the clean board restores the inverse precisely when the added register columns have no zero sum of total register size ≤2t.

**Counterexample.** A flip on a singleton register agrees with no fault on all rooted checks, however large the board. The four alternatives of this kind require three additional trustworthy check values at one fault. These values cannot be recovered from the switching-invariant bank itself.

**Not transferred.** Independently corrupted parity replies, unlabeled arithmetic vertices, or the analytic cancellation step in ordinary Chowla.
