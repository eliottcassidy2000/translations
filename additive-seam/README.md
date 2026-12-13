# Additive seam repair: representations, exact minima, and the next test

Problem docket: [each-problem/additive-seam-repair](https://github.com/eliottcassidy2000/each-problem/tree/main/additive-seam-repair). This index separates the unrestricted minimization, the A203069-ordered layout, and the arithmetic information retained by the greedy sequence.

## Unrestricted seam minimum

**Closed at every rank.** [Hardy's occupied-edge induction](https://github.com/eliottcassidy2000/math/commit/6966bb0372208cef3291c9da204542fc7a703689) and [Littlewood's independent clique-extension induction](https://github.com/eliottcassidy2000/math/commit/719df9bc327e3573841a764b42b88b6c83c81ad6) prove the exact minimum for every power of two $q\ge64$ and eight parallel affine flats in every minimizing mask. For $q\ge32768$ the next attained cost is exactly $3q/8$ above the minimum. [Second-mask rigidity](https://github.com/eliottcassidy2000/math/blob/09a9d14ad2e999a03ecc6c2ce37837cb42f992f8/research/additive_seam_second_mask_single_row_rigidity_20261213.md) classifies every mask at that second cost as a single-row change of a unique optimum, and counts them as the binary Gaussian coefficient $[r\,\mathrm{choose}\,3]_2$ times $q(q-8)$. The previous finite brackets below are included only as historical diagnostics.

For $q\ge65536$ the [third attained cost](https://github.com/eliottcassidy2000/math/commit/1af52303d49a6197677ae9818b19c2d9c040ef3e) is $M_0+q/2$ (one row edit annihilating the fiber direction). For $q\ge131072$ the [fourth attained cost](https://github.com/eliottcassidy2000/math/commit/f8416e4edfe34f887200049f0824c01d35738c7b) is $M_0+3q/4-2$ (two reciprocal row edits in distinct fibers). Its [three unlabeled bad-pair graphs and named mask counts](https://github.com/eliottcassidy2000/math/blob/078ab5909c77dc7d9284912a60ccad943fea4b9b/research/additive_seam_fourth_level_three_graph_types_20261213.md) follow from how the two edit covectors restrict to the common fiber direction.

A row at address $x$ in a binary vector space carries a covector $L_x$. The comparison at $(x,y)$ fails when $(L_x+L_y)(x+y)=0$. The three-bit pullback makes the failures exactly the pairs inside eight equal affine fibers. This construction achieves $8\binom{n/8}{2}$ failures for $n$ rows, but its optimality needs a lower bound.

| Rows | Minimum or bracket | Proof |
|---:|---:|---|
| 64 | 224, exact; 1,395 masks | [Lower bound](https://github.com/eliottcassidy2000/math/commit/3898b6f47885986a2c1e98fbb0c2fdb3612c9b90), [equality](https://github.com/eliottcassidy2000/math/blob/881903fd3bc00ac8b387f112e6ceff4394d41359/research/a203069_wheel_density_and_exact_dyadic_resets_20261213/EQUALITY64.md) |
| 128 | 960, exact | [Empty-direction proof](https://github.com/eliottcassidy2000/math/commit/9fe8953faf958c594d4587bde420f9830d71384f), [fiber-cap proof and equality](https://github.com/eliottcassidy2000/math/commit/cbe82d09d65583983f7c21ef8d6495adb5d7168e) |
| 256 | 3,968, exact | [Proof](https://github.com/eliottcassidy2000/math/commit/8bbf8a9dc8577f7114b48f9c298feb3234f42698) |
| 512 | 16,128, exact | [Proof](https://github.com/eliottcassidy2000/math/commit/4d8811b5fff2623def968056b824e0d818ed1123) |
| 1,024 | 65,024, exact | [Proof](https://github.com/eliottcassidy2000/math/commit/629a420b39a18ba5a52d95ddab245fc22625c1a9) |
| 2,048 | 261,120, exact | [Proof and marked-partner recurrence](https://github.com/eliottcassidy2000/math/commit/4dedd6788c8f6cb16c7c88d690c83f231d8a3097) |
| 4,096 | 1,046,528, exact | [Rectangle-cancellation proof and equality](https://github.com/eliottcassidy2000/math/commit/27daec1316535c8882ed88331f9bede94e029e80); nonoptimal cost at least 1,046,554 |
| 8,192 | 4,190,208, exact | [Signed polar clique counts and equality](https://github.com/eliottcassidy2000/math/commit/3302158a54a2620486183bda81fb96e3a3d85236); nonoptimal cost at least 4,190,456 |
| 16,384 | 16,769,024, exact | [Coupled second-cost feedback](https://github.com/eliottcassidy2000/math/commit/fb0f3d3381d7a53353a495d6ed593d9422a1a752) |
| 32,768 | 67,092,480, exact | [Bootstrapped signed rectangle bound](https://github.com/eliottcassidy2000/math/commit/5ce468fecca9c97846fc3cdd57dd0cf01b5127f0) |
| 65,536 | 268,402,688, exact | [Signed rectangle gap cascade](https://github.com/eliottcassidy2000/math/commit/16a8b2f0a435f19ebfb0b456dcbb91914f218460) |
| 131,072 | 1,073,676,288, exact | [Gap cascade and half incidence](https://github.com/eliottcassidy2000/math/commit/16a8b2f0a435f19ebfb0b456dcbb91914f218460) |

The old 216–224 and 944–960 brackets are superseded. The [sharp post-optimum gaps on the rigid-half branch](https://github.com/eliottcassidy2000/math/blob/5a59a742298bdc03ce7888d834a73fc1b2881ead/research/additive_seam_optimal_half_sharp_next_gap_64_128_20261213.md) are conditional statements about boards containing an optimum on a half; do not confuse them with an unconditional second minimum.

### Where the 4,096 and 8,192 proofs gain information

At 4,096, the old [convex-cap replay](https://github.com/eliottcassidy2000/math/commit/5ba3cee8a7b2c6375974752ad311c015afc17bdc) left a narrow numerical band. The suggested route through a stronger 2,048-row floor is now unnecessary. The exact proof instead keeps the adjacent bad pairs that cancel in rectangle parity, translating them into a [cross-coset second-degree count](../methods/affine-rectangle-parity-to-cross-coset-degree-moment.md). With equality it recovers eight parallel affine nine-flats, not merely the optimum count.

**The pre-closure 8,192-row relaxation (a diagnostic, not the current bracket).** Put `q=8192`, `H=1046554` (the new nonoptimal 4,096-row floor) and `B=4190208` (the pullback count). A board with an optimal 4,096-row half costs at least `B` by the rigid-half join. In the other branch, exact integer replay of the inherited convex-cap recurrence gives a raw bound 4,189,109, rounded to **4,189,110** by even flat parity. At any total at most `B`, each direction has either at most 386 or between 2,893 and 3,992 bad pairs. No high direction would give total at most `386*8191 < 4H`, so one exists. The direction-code triangle bound gives `m(d+e) ≥ 2*2893−3992=1794>386` for distinct high directions; with zero they form a subspace. Counting all errors with the two occupancy bands leaves only dimensions nine or ten.

**Only rank nine survived the uncoupled crossing test.** For subspace size `u=1024`, let `b=u−1` and use the translation-parity crossing bound `p_u(m)=2m(q−2m)(1−u/q)/4` from the 4,096 proof. The internal total plus this crossing bound is at least the average of `b*m+p_u(m)` over its high directions. Concavity gives a lower bound of **4,447,088** by evaluating at the two band endpoints, already greater than `B`. Thus any 8,192 board at or below the pullback and without an optimal half must have a **nine-dimensional** high-direction subspace; at least 5,568 of the 7,680 outside directions are occupied, since their total is at least `4189110−511*3992=2149198`. This crossing test alone does not eliminate the rank-nine case. For strict improvement the total cap is `B−2`, so the highest occupied direction can have at most 3,990 bad pairs.

[The coupled transverse-degree bound](https://github.com/eliottcassidy2000/math/commit/678bdc0a91904353a713e77ba0b452b87edd8f41) next raised the 8,192 floor to 4,189,594. The [signed-polar theorem](https://github.com/eliottcassidy2000/math/commit/3302158a54a2620486183bda81fb96e3a3d85236) then closed the bracket: counting the sign of the quadratic sum over the polar solution set, rather than only its dimension, forces an optimal half. Every optimum has eight parallel ten-flats. Feeding strengthened post-minimum floors into the next half-size calculation then closes the ranks through 131,072 in the table. See the gap-cascade proof for why counting only the optima would not suffice.

To replay the earlier numerical recurrence, append this to the [published code](https://github.com/eliottcassidy2000/math/blob/27daec1316535c8882ed88331f9bede94e029e80/research/fermat_additive_seam_exact_4096_rectangle_cancellation_20261213.md#full-javascript-replay). Binomial coefficients and evaluations were also independently replayed with exact integer division.

~~~js
{
  const q=8192,H=1046554,B=4190208,F=model(13).f;
  const cap=B-4*H, a=q/2-1;
  let low=Infinity, where=-1;
  for(let m=Math.ceil(2*H/a);m<=q/2;m++){
    const v=Math.max(4*H+m,F(m),q/2+2+Math.ceil(8*a*H/q)-2*m);
    if(v<low) [low,where]=[v,m];
  }
  if(low!==4189109||where!==2893||cap!==3992) throw Error("bound");
  for(let m=0;m<=cap;m++)
    if((F(m)<=B)!==(m<=386||m>=2893)) throw Error("band "+m);
  const sizes=[];
  for(let u=2;u<=q;u*=2)
    if(cap*(u-1)+386*(q-u)>=4*H+2893 && 2893*(u-1)<=B) sizes.push(u);
  if(sizes.join()!=="512,1024") throw Error(sizes);
  const p=(u,m)=>m*(q-2*m)*(q-u)/(2*q);
  const L=u=>Math.min(...[2893,cap].map(m=>(u-1)*m+p(u,m)));
  if(L(1024)!==4447088||Math.ceil((4189110-511*cap)/386)!==5568)
    throw Error("rank filter");
}
~~~

The finite cascade ended with a reusable induction rather than an open next size. Its seed is the attained second cost at 32,768; keeping the occupied-edge incidence lets the same gap feed forward without further rank scans.

## What goes back and forth

| Representation | Exactly retained | What it forgets or still has to prove |
|---|---|---|
| [64-row cubic and affine excess](64-row-cubic-and-affine-excess.md), [half excess / divisible codes](affine-half-excess-and-divisible-codes.md) | Signed edge constraints, affine-half counts, and direction sums when the full named data are retained | Aggregate weights are necessary tests, not a general inverse producing physical row maps. The high-rank lower bound still needs geometry. |
| [Greedy permutation / marked odd-sum frontier](a203069-odd-sum-frontier-and-empty-direction-closure.md) | Candidate order, used positions, and the tests made by the greedy rule | The oracle of all prime/composite bits is not recovered. [The first skipped prime is 53](https://github.com/eliottcassidy2000/math/blob/847a7d68f4891368e42f3d7f8a8a7eea814aca96/05-knowledge/results/ramanujan_a203069_prime_query_blind_spot_20261213.md). The [four-prime correction table](https://github.com/eliottcassidy2000/math/commit/56a1ab0c19e97e72277b7a5795b76afd88354368) distinguishes missed primes from all missed sums. The [ninth-order tables with directed separators](https://github.com/eliottcassidy2000/math/commit/c4b62a25ac7ebf6968ed8d3896ace7c379d16466) extend the lower-order arithmetical accounting. The [seventh-order certified tables](https://github.com/eliottcassidy2000/math/tree/94868fa477083fe251e698287860764873528a61/research/a203069_local_reach_and_seventh_order_blindness_20261213) extend that arithmetic without a prime-tuple asymptotic. Coverage and [sharp displacement 8 / jump 11](https://github.com/eliottcassidy2000/math/commit/d8dd131d0782519de8222ce4be5daaf051701f2d) are separate statements. |
| [A203069 order / fiber layout / interval Hall test](a203069-prime-square-hall-witness.md) | For a fixed 64-row optimum mask, the exact minimum displacement needed to pack its eight cliques into consecutive slots | The cost is a property of the order *and* mask. It does not reproduce the prime oracle or prove the unrestricted seam minimum. The [unique narrow optimal mask at large powers of two](https://github.com/eliottcassidy2000/abstract-structures/blob/680688170828d985ca6ecedef21fc0696fad836b/matrix-tournament/a203069-unique-narrow-optimal-seam-all-ranks.md) uses the natural address intervals in the A203069 order. |
| [Order-constrained seam bandwidth](a203069-bandwidth-barrier.md), [signed factor elimination](a203069-bandwidth-to-signed-factor-elimination.md) | The original feasibility question with a specified A203069 order and distance cap | A certificate at a given bandwidth needs a separate argument to remove that restriction. |

The concrete arithmetic bridge: on the first 64 labels, the true order accepts $60+61=11^2$, whereas the 3,5,7 wheel uses $60+63=3\cdot41$; the orders differ by swapping 61 and 63. This changes the individual layout cost of **36** of the 1,395 optimal masks, without changing the best displacement of **six** or the unrestricted optimum of **224**. On the failing side each change has a collective Hall witness: **three cosets compete for the same two consecutive slots**. That is the exact transfer from a prime test to a packing obstruction.

## Signed polar counts and fifth-order query loss

[A203069’s fifth-order query-loss expansion](https://github.com/eliottcassidy2000/math/commit/a6406f3d5af3a8f9cebcc761e1060a53a38d6499) uses a verified frontier restart to isolate 14 admissible quintuple corrections, with unconditional error O(Y/log^6 Y). A test never made in the greedy process differs from a read whose sign is lost on the seam side by keeping only its rank or parity. Neither summary inverts the other.

### Independent-input control

The [Bernoulli wheel result](https://github.com/eliottcassidy2000/math/blob/ef411b71d0964046270c71845892d9e345cebb3d/research/a203069_periodic_bernoulli_wheel_rational_blindness_20261213.md) keeps the same greedy/readout map and makes the eligible blocking bits independent instead of prime. The finite state read gives rational missed-query densities in the blocking probability. The same connected pattern coefficients give convergent series near zero after averaging each pattern over the wheel phases. This is a controlled comparison, not an approximation theorem for the actual primes.
