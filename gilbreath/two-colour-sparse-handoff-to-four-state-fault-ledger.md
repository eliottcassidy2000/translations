# Two-colour all-depth handoff ↔ four-state linear fault ledger

**Mark and carrier:** Starting from wall one, the paired endpoint observer marks whether the first interior half-entry at each depth is at least two. On a chosen depth set the physical differential gives the XOR of those marks. Color named depths using known half-entry parity (or another fixed named mark).

**Exact reduction:** Under at most one failure per colour, the two colour parities are the two presence bits. Their zero pair certifies every step of the collar, not just its terminal wall. A two-color vector can be recovered as a presence ledger but cannot name individual failing depths without additional addressing. Report faults must attach to the returned XORs, not hidden common input cells. With one wrong report the exact budget is five fixed/four adaptive; with two it is eight/seven.

**Failed transfer:** Without the sparse-colour promise a pair of failures in the same colour is invisible to every whole-colour parity. The Rule-90 half-entry parity does not supply this sparsity, and the two-colour check does not prove it for prime gaps.

[Exact proof and distinct report model](https://github.com/eliottcassidy2000/math/blob/65a8ccc1b7dc7d243545168b5850f397667e48b9/research/heraclitus_gilbreath_two_color_wall_syndrome_fault_budgets.md).
