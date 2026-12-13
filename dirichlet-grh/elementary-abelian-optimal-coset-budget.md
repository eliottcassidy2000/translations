# Compressing a hyperplane zeta register after partial Galois fusion

The [dual hyperplane identity](https://github.com/eliottcassidy2000/math/commit/17375d56c50f9501b06fc29b6ae8ad20a6cd24e2) partitions the nontrivial characters of an elementary abelian group E of order p^r by their unique hyperplane kernels. With E as the ambient group and only index-p cosets allowed, every hyperplane must be tested: omitting one leaves its nontrivial character orders formally invisible. This rank-one restriction matters; larger quotients need not obey the same minimum.

For a larger G containing E, conjugation identifies some of the hyperplanes. Partition them into G-conjugacy classes, with representative H_j and positive multiplicity u_j, so Σu_j=m. Then the same product identity groups as
```
∏_j ζ_(L^H_j)^(u_j) = ζ_L · ζ_(L^E)^(m−1).
```
Now observe each representative **only once**: the unweighted positive product has exactly the same union of off-line zeros as the left hand side with its multiplicities. A single positive prime-knot inequality for the sum of these representative coset weights therefore tests full Dedekind RH. It costs [G:E]p per conjugacy class, not per hyperplane. No separate trivial mode is required. If only relative RH over L^E is wanted, subtract the G/E row once per representative and use the corresponding entire quotient product. Its zero set is unchanged by restoring the u_j powers. This last claim holds even when the u_j are different: all constituent relative quotients are entire by Aramata–Brauer, so replacing positive multiplicities by one cannot remove any zeros. With the original multiplicities u_j the relative character is reg_G−χ_(G/E), so split primes are its only positive jumps. Compressing to one copy per class preserves the zero set, but need not preserve this jump-sign pattern.

Thus Galois fusion can be used as an arithmetic compression independently of whether the resulting observed permutation character still reconstructs the regular character by itself. The nontrivial step is preserving the support of *zero multiplicities*, not every original coefficient.
