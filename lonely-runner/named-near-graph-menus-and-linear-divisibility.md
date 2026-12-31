# Lonely runner: exact named graph menus as integer divisibility tests

**Domain.** In [Lonely Runner](https://github.com/eliottcassidy2000/each-problem/tree/main/lonely-runner), fix n≥2, observer x₀=0 and x_i=t v_i modulo one. The n−1 speeds are distinct positive integers. Join i,j when circular distance is **strictly less** than 1/n. A menu is the set of labeled graphs visited over an entire period. One may mark the observer and forget other names by taking a finite permutation quotient.

## Translation

For each labeled graph G take the set S_G in the (n−1)-torus given by its edge tests and the complementary **closed** nonedge tests. This is a rational polyhedral set: on the unit cube each edge means |x_i−x_j|<1/n or |x_i−x_j|>1−1/n. For a proposed exact menu M impose

    AND over G in M:       Hit(v,S_G)
    AND over G outside M:  NOT Hit(v,S_G).

The quantifier on time is separate for each hit, the integer bank is common. The [closed-face recursion](https://github.com/eliottcassidy2000/each-problem/commit/d92d12002a03ed61062f99af2bbe2113549ec39f) tests each hit by a fixed Boolean combination of gcd divisibilities. [Eliminating both polarities](https://github.com/eliottcassidy2000/each-problem/commit/6c2107ab719552f4f8219816b008fcf170fdf092) converts existence of such a bank within an integer-affine family, with linear inequality and divisibility restrictions on its parameters, to existential linear arithmetic with divisibility. For an unlabeled type, replace its single hit by a disjunction over allowed labelings **before** negating. A primitive bank, if required, is enforced by gcd(v) dividing 1.

**Inverse.** The truth vector gives the exact unordered menu. In particular an isolated observer in any visited graph is exactly a closed loneliness witness. Neither chronological order nor duration is recovered. Scaling speeds preserves this menu while multiplying the traversal count. Testing a whole menu is not the same as testing its members separately on different banks.

## What changes when the observation is refined?

* The [unit interval characterization](https://github.com/eliottcassidy2000/each-problem/commit/a369133fc6b1f78f50b9b2e6e9285322657cdf86) lists the possible individual graphs. One [CRT bank](https://github.com/eliottcassidy2000/each-problem/commit/9852379e751a8cab8e06c2f1d315c7eff67c2a23) realizes all of them. That does not determine which smaller exact menus occur.
* Retain instead sectors a_i=floor(n x_i) and the weak order of residuals u_i=n x_i−a_i including zero. This determines the graph: equal sectors give an edge and sectors differing by +1 cyclically give an edge in that direction precisely when the residual decreases. Test both directions (important for n=2). All other pairs are nonedges. The graph does not invert this map: when n=3, (x₁,x₂)=(1/3,2/3) and (2/3,1/3) both have no edges.
* All these refined faces require [J_(n−1)(n)/φ(n) banks](https://github.com/eliottcassidy2000/each-problem/commit/e2040def5819af914d0e12265257ef1214d73a0d). In contrast one bank realizes all open chambers. At the coarsest graph level, the only graph that needs a wall is the edgeless graph.

**Burden left.** The translation makes finite exact-menu questions decidable at fixed n but the formula can be huge. No search for a counterexample-free parameter class is executed here, and no uniform proof in n is implied.
