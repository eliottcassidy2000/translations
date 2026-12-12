# The order-five read has an exact principal multiplicity debt

Use the [split-minus-order-five knot test and its blind face](https://github.com/eliottcassidy2000/math/commit/ea7f5560e822e927beadd18ff7532b6cdf980e55). Let I₅ be the entire induced augmentation packet for C₅, with prime weights (48,0,0,−2) on orders (1,2,3,5). At a point ρ off the critical line in the open right half-strip let z=ordρ ζ, j=(ordρ I₅)/2, and R=ordρ(ζ_L/ζ). Then
```
0 ≤ R ≤ 3j + 2z.
```
Both coefficients are sharp in the proper-subgroup order cone, even if all positive Dedekind multiplicities are kept. Thus the missing signal of the order-five packet is exactly a possible principal zero; it cannot hide an off-line closure zero at a point where ζ is nonvanishing.

To prove the bound, set u equal to the sum of the orders of the two degree-three Artin factors, b to the degree-four order, and c to the degree-five order. The latter factor is the entire induced A₄ Hecke packet, so c≥0. The degree-five permutation representation on the natural labels is 1+ρ₄, so nonnegativity of the associated Dedekind order gives b≥−z. Now the character identities give j=u+2b+2c and R=3u+4b+5c, hence R=3j−2b−c ≤3j+2z. The lower bound is Aramata–Brauer. The formal blind witness (z,a,a′,b,c)=(1,1,1,−1,0) attains the principal coefficient; the genuine formal character ρ₃+ρ₃′ with z=0 attains the packet coefficient.

In particular the two-class lower test with weights (24,0,0,−1) at split primes, **plus** the separate one-sided ζ prime-knot test, is equivalent to absolute Dedekind RH. No extra nonprincipal Frobenius class is needed in this two-stream formulation. The analytic argument for the sparse test is the same one-sided Mellin step used for the order-two and order-three packets: it proves the absence of off-line I₅ zeros if the arithmetic bound holds, not the bound itself. The principal test can be taken in the [same prime-knot format](./prime-knot-and-midpoint-register.md).

This is a sharp local domination result rather than a claim that the formal witnesses are actual zeros. It separates which discrepancy can be charged to the principal stream from which is genuinely invisible to the sparse nonprincipal read.
