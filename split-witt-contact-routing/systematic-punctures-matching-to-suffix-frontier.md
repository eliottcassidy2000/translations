# Systematic deletions ↔ matched-edge cuts, with a suffix feasibility check

Fix the Q5 addresses and three appended binary coordinates. A full systematic Q8 lift induces a projected perfect matching. If a deletion mask D contains d whole matched edges, its restriction leaves exactly |D|−2d isolated marks. The full matching bank supplies a constructive lower bound for every mask. The reverse needs more than a projected matching: lifts may lack a full parent. Use the exact local suffix constraints (distance-two addresses cannot have the same suffix, distance-one addresses cannot have suffix distance one, and equal suffixes there form a matching).

For seven deletions, 105 projected matchings give at least seven marks except on six isometry shapes. A separate suffix feasibility audit excludes seven on those six, so five is optimal there. Hardy's independent nine-mark census determines which remaining masks exceed the full-parent ceiling of seven. [Proof, exact counts, and replay](https://github.com/eliottcassidy2000/math/blob/10ea2637413f698b9714f30052bbcc8147b9f54a/research/heraclitus-witt-seven-systematic-punctures-complete-frontier.md).

The matching map preserves endpoint ownership but forgets the physical suffixes and which incomplete lifts reconstruct a parent. The result is limited to this finite systematic model.
