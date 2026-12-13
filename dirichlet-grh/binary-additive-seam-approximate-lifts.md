# Approximate additive seams also have a quantitative obstruction

Take the [additive address chart](https://github.com/eliottcassidy2000/math/commit/62ad8693ff075c87f6666baf332a8b9e1f9ed8cd) on E=F₂^e, q=2^e. Choose any covectors l_i on the q rows. An edge ij is correct when (l_i+l_j)(i+j)=1. Let B be the number of incorrect edges. Even without exact feasibility, there is a quantitative gap:
```
q(q−D)/(2D) ≤ B ≤ q(q−8)/16  (some choice attains the upper bound, for e≥3),
D=2e+1 for even e, and D=2e+2 for odd e.
```
The lower bound is for every choice and can be rounded up. The upper bound is existential, not asserted optimal. The affine dual squared error is 4B when this chart is used for the projected hyperoval.

To prove the lower bound, take a set of k vertices with every pair correct and choose a base vertex. Translate the corresponding points (i,l_i) in the hyperbolic space E⊕E*. The k−1 remaining vectors all have quadratic value 1 and pairwise polar product 1. The polar Gram rank is k−1 if k−1 is even and k−2 otherwise, so k≤2e+2. At k=2e+2 those 2e+1 vectors span the full ambient space, and their sum is zero: the all-ones vector generates the Gram kernel, which equals the linear dependence kernel because the ambient polar pairing is nondegenerate. But the quadratic value of their sum is (2e+1)+binom(2e+1,2)≡e+1 mod 2. Therefore equality in the clique bound is impossible when e is even. The bad-edge graph has independence number at most D. The elementary greedy random-order bound α≥Σ_i1/(1+deg(i))≥q²/(q+2B) now proves the lower bound; keep each vertex whose random priority is earliest in its closed neighborhood.

For the upper bound, take a valid 8-row additive lift on F₂³ from the [rank-seven local construction](https://github.com/eliottcassidy2000/math/commit/d4a195fd7619bdd239329f824b4d3ad5084ed710). Pull back its covectors along any fixed surjection π:E→F₂³: put l_i=π* l^old_(π i). All pairs in different fibers satisfy the equation, and all pairs in the same fiber fail. Thus the error graph is exactly eight isolated cliques of size q/8, giving 8·binom(q/8,2)=q(q−8)/16. The construction preserves the quotient address relations exactly; it intentionally spends all its error inside fibers.

For the first blocked additive case e=4, this gives 7≤B≤8. A degree-parity invariant excludes seven errors, so the exact minimum is eight.


## The first blocked case: exactly eight failures

For e≥2, the parity of the bad degree at i is 1+L(i)+c, where L=Σ_j l_j is a linear functional and c=Σ_j l_j(j). Indeed sum 1+(l_i+l_j)(i+j) over j≠i: the constant contributes one, the l_i term vanishes because Σ_j(i+j)=0, and the l_j term contributes L(i)+c. Thus the number of odd-degree vertices is either 0, q/2 or q.

At e=4 the correct-clique upper bound gives ≤9 for the independence number of the bad-edge graph. A graph on sixteen vertices with seven edges and independence number at most nine must have its edges pairwise disjoint: if two edges share a vertex, that one vertex and at most one endpoint of each of the other five edges cover all seven, leaving an independent set of size at least ten. Seven disjoint edges give fourteen odd-degree vertices, contrary to the only possibilities 0,8,16. Fewer than seven were already excluded by the clique bound. The eight-fiber pullback construction attains eight, so the minimum squared affine-cover error is exactly 32 in this additive chart.

## The eight errors must all lie in one direction

The [balanced K6 certificate](https://github.com/eliottcassidy2000/math/commit/334a81715a135423a6a436ef26c6d5370370c7d0) strengthens the exact minimum to an equality classification. On F₂⁴ let a certificate be any six distinct addresses with XOR zero. At each vertex in that six-set the XOR of its five edge labels equals the XOR of the six addresses, so every certificate contains an odd number of errors. The affine group is transitive on unordered pairs and preserves the certificate family. Therefore if there are exactly eight errors in the whole board, the mean number per certificate is 15·8/120=1. Every certificate must then contain exactly one error.

Any two disjoint erroneous pairs of different directions have four endpoints with nonzero XOR δ. There are eight disjoint pairs of direction δ on the whole board and at most four meet one of these endpoints. Add an unused pair to get a six-point certificate with two errors, impossible. Two erroneous pairs sharing an endpoint likewise belong to some six-point certificate: translate their three distinct endpoints to 0,a,b, pick c outside span(a,b), and add the three addresses c, c+a, a+b. These are distinct from the three original addresses and have XOR a+b, as required. Hence the erroneous pairs are disjoint and all parallel. Conversely the eight-fiber pullback can realize the matching in any nonzero direction by choosing that direction as the kernel of the projection onto F₂³. There are exactly fifteen possible optimal error masks, although many covector assignments may produce each mask.


## Exact count of optimal assignments

For each of the fifteen directions, choose one pullback assignment with that parallel error mask. Any other assignment with exactly the same mask differs from it by covectors d_i satisfying (d_i+d_j)(i+j)=0 on every edge. Put f_i=d_i+d_0, so f_0=0. Taking j=0 gives f_i(i)=0. For general i,j the equation now says f_i(j)=f_j(i). Thus B(i,j)=f_i(j) is linear in j by definition and linear in i by symmetry, and its zero diagonal makes it alternating. Conversely every common covector d_0 plus alternating form gives the same error mask.

There are 2^4 common covectors and 2^6 alternating forms in dimension four. It follows that there are exactly **15·2^10=15,360** optimal covector assignments, partitioned into fifteen affine families of size 1,024. This specializes the [homogeneous alternating-form law](https://github.com/eliottcassidy2000/math/commit/2aa245439452842ecf97daf27feb23629ab21efb) to the first dimension where no exact additive lift exists. In particular every optimal assignment differs from an eight-row pullback by a homogeneous correction; there are no additional optimal error geometries.
