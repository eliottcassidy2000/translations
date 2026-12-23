# Tournament arc cube ↔ pinned binary height residual

Both are exact real Walsh expansions of functions on independent signs, but the map is to **coefficients**, not an isomorphism between configuration spaces.

- [Hamilton paths](https://github.com/eliottcassidy2000/each-problem/commit/a3dae6a646984105d0b76c9b01ca8b276ab70c96): independent edge signs; supported monomials are even path forests. A matching read is independent of H; a wedge suffices for nonconstant conditional mean. At order six, 60 quadratic and 450 quartic monomials.
- [Height residual](https://github.com/eliottcassidy2000/each-problem/commit/b3f0f767eb302c4861764b7f3436fe61f3ec0222): independent interior bits after fixing odd-word endpoints; two singleton coefficients −1/4 and every pair coefficient a_d/4, with a_1=−3/4, a_d=2^(−d−1) otherwise. Exact variance 7r/192+1/72+4^(−r)/9.
- Orthogonality translates coefficients into exact variance and conditional mean by retaining supports contained in an observation set. Walsh inversion recovers the function on its original cube. It does not preserve the geometry of the supports across cubes: two disjoint arcs vanish, two separated word bits do not.

The physical proof burden is to exhibit an actual induced tournament realization of a given word and preserve the needed coefficient map under growth. No map here gives universal Chan–Pak coverage, prime adjacency or a shtuka realization.