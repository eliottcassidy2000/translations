# Centered Gilbreath packets → weighted wheel fibers

A normalized packet of 2k−1 gaps with all gaps 1 except its central gap 1+c gives two offset intervals [0,k−1] and [k+c,2k+c−1]. Keep the scale 2m, the seam c, and the starting residue. For odd wheel primes not dividing 2m, reduction yields two marked cyclic arcs. Intersect their complementary arcs and undo the sign and scaling on the start to recover exactly the allowed starting residues. CRT is a bijection from simultaneous wheel starts to the product of those local intersections.

Keeping only whether the product is empty loses fiber sizes. For k=4 nonempty sizes on the 35-wheel are 1,1,2,2,3, so sampling an admissible seam and sampling a surviving pair are distinct. The reverse map from wheel data recovers only congruence labels, not a literal amplitude or an actual prime occurrence. External gap compositeness and position of the prime-3 wall are not encoded.

[Pinned proof and replay](https://github.com/eliottcassidy2000/math/blob/49b24e9f316decf33d16cfdf9b24632913a0e861/research/heraclitus_gilbreath_centered_spike_phase_weights_20261214.md).
