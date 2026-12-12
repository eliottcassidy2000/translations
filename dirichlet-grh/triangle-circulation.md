# Dirichlet GRH as a signed triangle-energy bound

Scope: the family of Dirichlet L-functions (including ζ). The translation is reversible for each fixed modulus and separates the actual cancellation step from the graph encoding. It uses the [prime-counting estimates and explicit-formula setup](https://doi.org/10.1093/qmath/haad031) in the usual fixed-modulus form; no newly asserted GRH proof is imported.

Fix q and write G=(Z/qZ)^×, g=|G|. For real X≥2 put
```
a_r(X) = Σ_(p≤X, p≡r mod q) (1−p/X) log p,
A = Σ_r a_r.
```
Build two shores L_r,R_r for r∈G plus a master apex o. In the tournament put all L→R, all R→o and all o→L; orient each shore arbitrarily. Give the arc o→L_r and the arc R_r→o weight a_r, and give every cross arc weight one. The tagged directed triangles through o have mass a_r a_s. Then the signed triangle comparison
```
E_q(X) = Σ_r mass(o,L_r,R_r) − (1/g)Σ_(r,s) mass(o,L_r,R_s)
       = Σ_r (a_r−A/g)^2
       = (1/g)Σ_(r<s) (a_r−a_s)^2
```
is exact and nonnegative. The full positivity target
```
E_q(X) + (A−X/2)^2/g = O_(q,ε)(X^(1+ε))  for every ε>0
```
is equivalent to Dirichlet GRH at q, including the principal zeta mode. It is enough to use nontrivial character modes in E and keep the separate one-dimensional count. Dropping that count cannot establish the zeta part.

## Why it is equivalent

Character orthogonality gives E_q=(1/g)Σ_(χ≠1)|Σ_r χ(r)a_r|². This proves the comparison in either direction for a fixed finite q. Replacing primes by prime powers with von Mangoldt weights introduces at most O(√X log²X), in each character or principal mode: bound the square and higher-power sums directly. Under GRH, the fixed-q explicit formula followed by partial summation gives O_q(√X log²(qX)) after removing the principal term X/2.

Conversely the asserted bound gives a smoothed von Mangoldt error O_(q,ε)(X^(1/2+ε)) per character. For Re(s)>1, integrating the smoothed von Mangoldt sum against X^(−s−1) from 1 to infinity gives −L′(s,χ)/(s(s+1)L(s,χ)). This follows by integrating 1−n/X on X≥n. After subtracting the principal term, the error integrals continue holomorphically to Re(s)>1/2 (changing the lower endpoint changes an entire function). Thus no L-function has a zero in that half-plane. Use the functional equation and conjugate characters for the other half. Imprimitive Euler factors have no zeros there. This proof handles all fixed q separately; a conductor-uniform claim would require tracking constants and is not inferred from this equivalence.

## The smallest linear contrast bank and the gluing caution

The off-diagonal mass is needed: independent upper bounds on the two unsigned triangle totals lose their cancellation. An alternative read has exactly g−1 marked contrasts, obtainable by taking the a_r−a_s on a spanning tree on the residue labels (one weighted read per edge). Those suffice to detect every nonprincipal component, because the only vector with zero differences across a connected graph is constant; fewer linear contrasts leave a nonconstant blind direction. One may recover all a_r with the total A in addition. For a fixed q the tree energy is equivalent up to constants, not isometric to the full complete-graph energy. This is the same local-to-global mechanism as [readout via named chart overlaps](https://github.com/eliottcassidy2000/each-problem/blob/main/erdos-600/petersen-charts-k33-overlap-register.md): which pairs are compared matters, not only how many. The proof burden that survives the translation is to bound the *signed* excess uniformly in X, not to show that the underlying tournament or its triangle polynomial exists.

The principal term is the earlier prime-area statistic divided by X; the nonprincipal part is an exact cross-residue second moment on the same cutoff. A tournament proof has to exploit arithmetic when the two shores are identified. Merely rewriting the energy as a positive Gram form or increasing the number of comparisons does not supply cancellation.
