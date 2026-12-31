# From a nine-site Gilbreath deck to a marked tournament clock

[Actual prime windows, deck replay, directed count](https://github.com/eliottcassidy2000/each-problem/commit/9a44610b66c0e9be4a1e08937890d9da93503b90) and [the runner clock](https://github.com/eliottcassidy2000/each-problem/commit/ff151d1e2b51ea4643ccaa1c4943362ff32e0a0e).

**Domain.** Nine sites with the distance multiset of twice {0,6,9,11,15,17,30,39,41}, up to translation. Use the unlabeled pair distances with multiplicities. The linked endpoint recursion enumerates all four possibilities after pinning the left endpoint.

**Map.** Center on the least site, halve, reduce mod 23. The residues are distinct. Direct x to y if y−x belongs to {1,…,11} mod 23. A change in origin does not matter; reflection reverses the tournament. Count Hamilton paths H.

**Inverse up to reflection.** If H=1059 the normalized set is the displayed one. If H=1459 it is {0,9,11,24,30,33,35,39,41}. In the first case the open half-gap apex is 3 and in the second 1, independent of reflection. For example, with the deck promised, the bit H>1200 is already necessary and sufficient in the sense that no constant read works. No general reconstruction from H alone is proposed. The original global prime-boundary question, and even this decoder on other distance decks, are separate problems.
