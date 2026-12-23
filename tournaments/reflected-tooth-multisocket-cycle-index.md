# Reflected tooth incidence ↔ odd-part partition cycle index

[All-order proof and replay](https://github.com/eliottcassidy2000/each-problem/commit/824dfb337ee70f47c699839ca062a59eed3c6752).

A converse-fixed tournament with a marked deletion subset corresponds bijectively to a named reversing-involution chart modulo its centralizer C2 wr S_m. The equivariant chart exists by odd automorphism order and Sylow conjugacy, also in the subset stabilizer. Burnside converts these orbits into odd partitions lambda of m, with weight 2^(e c+2Q)/z_lambda, where Q counts cyclic pair-index orbits. Multiply by (1+y)^e and product(1+y^(2l_i)) to retain the deletion size.

Preserved: marked incidence class, converse symmetry, deletion size, exact count. Not preserved by forgetting the chart and subset: distinct endpoint pairs, scalar Hamiltonian count, first-birth filtration. Inverse is categorical (choose and conjugate a reversing involution), not a unique numeric representative.

At n even, odd-size reflected sockets are impossible. At n=6, 12 fixed teeth have 32 fixed two-subset wires. This explains why a mirror-respecting two-vertex jump exists despite failure of a one-parent tree. The identity term gives the uniform leading coefficient, but not quotient uniformity under H; compare [height presentations](https://github.com/eliottcassidy2000/each-problem/commit/0d306c3efcd0730402b02bdf96c79301d239695d).
