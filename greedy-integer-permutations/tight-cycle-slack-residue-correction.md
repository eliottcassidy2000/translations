# Tight cycle mean ↔ bounded slack with a retained length residue

A cyclic cover is a closed walk in a finite shift register. Appending a bit x charges 8x−1. A potential reweights every edge to nonnegative integer slack without changing circuit totals. The invariant retained on a circuit is 8·(number of starts)−(length). The slope 1/8 identifies zero-slack circuits but not the integer corrections at positive slack.

**Forward dictionary.** Track register, accumulated slack and start count mod 3. At return these recover length mod 24. A zero-slack loop of length 24 extends any witness whose return visits its anchor, without changing the residue or slack.

**Reverse dictionary for long walks.** A bounded-slack closed walk either enters a cyclic zero-slack component or is short. Delete the cyclic vertices, topologically count tight-run lengths, and use one positive-slack edge to pay for each such run. In a visited component, a round trip to a named anchor can preserve length mod 24 at no slack cost. Consequently a finite anchor-reachability table certifies both directions for every sufficiently long clock.

**Exact instance.** The A203069 cover pattern has three tight components, and its tight DAG outside them has longest path of 43 edges. Above length 88, ceil(n/8) is exact except for lengths 7,14,15 mod 24, which require one extra start. In prime lengths at least 89 only 7 mod 24 remains. This is not a prime-tuple existence theorem. A mean-only statistic erases the three exceptional residue classes.

[Exact correction and replay](https://github.com/eliottcassidy2000/math/commit/21f3951ea3e67c002debf97c0449490a23293deb) · [Tight graph](https://github.com/eliottcassidy2000/math/commit/4388612922a6d5f78e27480bb5b5e3c2bcec4b7f) · [Archived Collatz mean-payoff potentials](https://github.com/eliottcassidy2000/math/blob/0e0301490cc82d95c67978cd2e35158ef4a90f84/01-canon/theorems/THM-4486-min-max-cycle-density-game.md).
