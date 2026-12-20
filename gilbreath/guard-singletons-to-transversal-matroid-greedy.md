# Singleton CRT guards ↔ a transversal matroid

Fix the chosen multi-hit prime classes. Replace each residual hole by one slot per missing hit. A remaining prime is a node connected to every slot for a hole it could guard. Subsets assignable by CRT without counting a hit twice correspond exactly to matchable subsets; a named matching gives the residues, with identical-slot permutations ignored. Increasing-prime greedy with augmenting paths now minimizes product exactly within this branch. It does not choose the multi-hit phases, and retaining only the matching size forgets phase counts and product costs.

[Proof and span-16 example](https://github.com/eliottcassidy2000/math/blob/4bc1e354097531b57f045d882dc9ca3b088d2c66/research/heraclitus-gilbreath-guard-price-matroid-singleton-tail.md).
