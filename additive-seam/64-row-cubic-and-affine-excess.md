# The 64-row additive seam → two divisible codes

**Exact for cubic row maps, and a necessary test otherwise.** Related dossier: [each-problem/absolute-shtuka](https://github.com/eliottcassidy2000/each-problem/tree/main/absolute-shtuka), where common marked frames distinguish finite matrix seams from an unmarked graph. This does not construct a shtuka or identify the seam with [A203069](../a203069/two-prime-clusters-and-twin-prime-counts.md).

A row covector is tested against its neighbor in each binary direction. Summing the errors over opposite affine halves and Walsh inverting gives a divisible code on the half normals. For a cubic map, each directional error is the zero count of a quadratic on five bits, hence a multiple of four. That upgrades the code to 32-divisibility. Residual length obstructions then prove that cubic maps need exactly 224 bad pairs on 64 rows.

Keeping the two halves separate gives an affine code. A designated repeated column links direction counts to bad degrees. At 216 errors every direction must contain bad pairs, and every degree must lie between four and nine. If the directional parity is zero, the first two multiplicity bits force some opposite pair of 32-row halves to contain at least 120 errors in total, so one has at least 60. The unrestricted bracket still reads 216–224. This is a forward exclusion test: allowable code profiles do not furnish actual row covectors.

[Proof and exact cutoffs](https://github.com/eliottcassidy2000/math/blob/e0140ca995a214232f7090dba5a2bf4da30213f5/research/ramanujan_additive_seam_cubic_exact_and_216_incidence_limits_20261213.md) · [Replay](https://github.com/eliottcassidy2000/math/blob/2ae61d84ac0df2b98201566cdb53422fa77f0751/research/replays/additive-seam-cubic-and-cap-seven.mjs).

## Later status: unrestricted optimum is 224

The older bracket and 216-endpoint analysis above are historical. [The anchored-group proof](https://github.com/eliottcassidy2000/math/blob/3898b6f47885986a2c1e98fbb0c2fdb3612c9b90/research/littlewood_additive_seam_exact_64_by_anchored_groups_20261213.md) rules out 50, 52 and 54 errors on 32 rows. Averaging then forces an optimal 32-row half in any 64-row minimizer, and the rigid-half cross-cost lower bound and the three-bit pullback give the exact unrestricted value **224**. The 128-row bracket subsequently closed at [960](https://github.com/eliottcassidy2000/math/commit/9fe8953faf958c594d4587bde420f9830d71384f), and the exact results have reached [261,120 at 2,048 rows](https://github.com/eliottcassidy2000/math/commit/4dedd6788c8f6cb16c7c88d690c83f231d8a3097).
