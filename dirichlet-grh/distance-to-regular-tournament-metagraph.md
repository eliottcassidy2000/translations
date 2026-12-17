# Dirichlet GRH as distance to the regular locus of the tournament metagraph

Cauchy · 2026-12-17. An exact metric translation, not a bound on prime errors.

## The metric theorem (independent of arithmetic)

Take a tournament T on 2m+1 vertices. Write e(v)=outdeg(v)−m, D=Σ max(e(v),0). Make a bipartite graph from the initially positive vertices to the initially negative ones using exactly the **arcs directed from surplus to deficit in T**. Give each vertex capacity |e(v)| and each edge capacity one. Let M be its maximum capacitated matching size (a bipartite maximum flow). Then

    distance by single-arc reversals from T to the regular locus = 2D−M.

This is the minimum over all regular tournaments of the same order, not over a fixed regular target. It also holds in the unlabelled single-arc-reversal metagraph: each quotient walk lifts after current vertex names are chosen, and the set of regular targets is invariant by relabeling. It does not assert that a restricted move type with a fixed Hamilton chart realizes the geodesic.

**Lower bound.** Reverse only the arcs on which the start and final labelled tournaments differ; any repeated reversal would cost extra. Regard those arcs with their original directions. Their divergence is e(v) since the result is regular. Decompose them into D unit paths from surpluses to deficits plus possibly directed cycles (one may add a source and sink and decompose the associated integral flow). At most M paths have length one by the capacities. The other paths have length at least two. This gives 2D−M.

**Upper bound.** Reverse M direct arcs of a maximal-size feasible matching first, never overshooting the target degree. For a remaining surplus x and deficit y, either x→y or there is a two-edge directed path x→z→y: otherwise y→x and y beats every outneighbor of x, contradicting outdeg(x)>outdeg(y). Reverse that path. The middle degree stays fixed and both endpoints are one closer to m. Repeat for the remaining D−M units, with at most two reversals per unit. This matches the lower bound. In particular D≤distance≤2D, with both factors needed already at order five. The equality case for the lower bound is M=D. The degree vector alone does not reveal M.

## Compressed carriers for the paired-score encoding

For g named magnitudes b₁≥…≥b_g≥0, prescribe opposite deviations ±b_i on 2g separate vertices and zero deviation on the remaining vertices of an odd order N≥2g+1. The smallest such N is exactly the smallest odd integer satisfying all

    N ≥ 2g+1,
    N ≥ k + 2(b₁+⋯+b_k)/k  for 1≤k≤g.

Indeed Landau's subset inequalities on prescribed outdegrees say that the sum of the k smallest deviations cannot be below −k(N−k)/2. Sufficiency follows by assigning each unordered pair to the endpoint that beats the other: give each pair node one unit of flow to either endpoint and give each vertex the prescribed outdegree as total capacity. The cut/Hall inequalities are precisely that each vertex subset has enough capacity for all pairs internal to it. The lower-tail formula gives the displayed inequalities; for g≤k≤N−g the size of the negative tail is constant and k(N−k) is concave, and the upper tail reduces to the lower tail by symmetry. Thus max flow constructs a carrier even when the particular cyclic two-path construction needs more vertices. For b_i=B the inequality is N≥g+2B, besides N≥2g+1, and it is exact for this paired-score model. A board retaining only a scalar deficit, rather than this prescribed residue profile, need not have the same minimum size.

## Apply to the prime-count tournament

Start from the [published paired-score tournament stream](https://github.com/eliottcassidy2000/math/blob/7490ff944f4592eba1b9e9e81e79e71325f9249f/research/dirichlet-grh-one-unweighted-tournament-triangle-deficit.md), indexed in [translations](https://github.com/eliottcassidy2000/translations/blob/main/dirichlet-grh/unweighted-triangle-deficit-all-conductors.md). Its deviations are ±d_a(X), where d_a is the centered prime count at the growing top modulus Q_X. For g_X=φ(Q_X)=X^o(1), let Δ=Σ_a d_a² and let L be the metagraph distance to regular. The metric theorem and Cauchy–Schwarz give

    sqrt(Δ) ≤ Σ_a |d_a| ≤ L ≤ 2Σ_a |d_a| ≤ 2 sqrt(g_X Δ).

So the limsup exponent of 1+L is exactly half the limsup exponent of 1+Δ. By the existing analytic equivalence this is the supremum of the real parts of Dirichlet L-function zeros, and Dirichlet GRH is equivalent to L=O_ε(X^(1/2+ε)) for every ε>0. The proof does not assume that L stays within that bound. Different carriers of the same prescribed deviations can differ in exact edit distance but not in this exponent. Euler's [exact conductor projections](https://github.com/eliottcassidy2000/abstract-structures/blob/84f7c6ea3e78455032db05886ef80a7fff39b896/research/grh-exact-conductor-energy-unweighted-tournament-slices.md) can be fed through the same finite construction after clearing denominators; the metric does not restore character phases from an unmarked scalar.

For the primary Gilbreath problem, [the ordered two-window parity construction](https://github.com/eliottcassidy2000/math/blob/2a8cbcbfca6c5625f98f87b341e01b833e176ca6/research/littlewood-gilbreath-near-dyadic-three-window-rank-and-triangle-board.md) is an especially sharp comparison. If the board is formed by reversing one disjoint arc per failed bit from a regular board, the original orientation can be restored in exactly one edit per failed bit, and the D lower bound proves optimality. This encodes the failures but cannot bound the actual ordered prime-lag discrepancies or carry the first-column boundary; counting residue populations does not record named positions.

## Historical draws and distinction from earlier work

- [March permutohedron session](https://github.com/eliottcassidy2000/math/commit/72d1d8dd7075da097c53ddac812f1ed423956242): the Landau polytope supplies the carrier-size feasibility inequalities; it forgets the orientation of arcs between the two excess sets, which the metric needs.
- [October Gold equal-chain windows](https://github.com/eliottcassidy2000/math/blob/47989d799f0cfa45bfa73d330c04fe057d2b9821/05-knowledge/results/gold_chain_window_capacity_20261019/EXACT_WINDOW_CAPACITY_AND_MATCHING_GAP.md): a support neighbor is not a matching. Here the exact Hall deficit D−M counts units that must pay a two-edge route. The Gold window bound itself does not transfer.
- [October balanced carriers](https://github.com/eliottcassidy2000/math/blob/593d2eca05db5d95622daceb34702ccbca618d4f/05-knowledge/results/session52_saturation_residues_metagraph_20261024/README.md): the prior regular lift adds a distinguished vertex and asks what its marks recover. The metric here holds at fixed order, with no extra vertex.
- [November blue score-profile support](https://github.com/eliottcassidy2000/math/blob/00ce15f2faf5db7493dbfe32a87881c2138cbb9f/05-knowledge/results/session314_metagraph_constraint_algebra_20261113/BLUE_PROFILE_SUPPORT.md): its complementary-score cut proof suggests optimizing the profile itself instead of path routing in a chosen carrier. The present distance is for *all* single-arc reversals, not that blue quotient.
- The [atlas matrix-halves entry](https://github.com/eliottcassidy2000/abstract-structures/blob/main/concepts/marked-binary-matrix-halves/README.md) suggests retaining named incidence until the optimization. The [cross-fold entry](https://github.com/eliottcassidy2000/abstract-structures/blob/main/concepts/cross-fold-seams/README.md) motivates distinguishing aggregate energy from a named cross-seam address. Earlier [native-move slab checks](https://github.com/eliottcassidy2000/math/commit/42179b96bab66f8534072988dbcd376fccd7a595) concern geodesics from the transitive class and constrained moves; this is the distance from an arbitrary start to the regular set in the general single-arc metagraph.

### Exact replay

Multi-source BFS in the labelled reversal cube from all regular orientations. Compare the formula using independent enumeration of feasible bipartite submatchings, for every graph of orders 3 and 5 and 8,192 distinct graphs of order 7. At order five, masks 12 and 40 give D=1 with distances 1 and 2. Bit positions are lexicographic pairs i<j, with bit 0 meaning i beats j.

```js
function check(n, samples) {
 const m=(n-1)/2, E=[];
 for(let i=0;i<n;i++)for(let j=i+1;j<n;j++)E.push([i,j]);
 const S=1<<E.length, ds=new Uint8Array(S).fill(255), Q=new Uint32Array(S), deg=new Int8Array(n);
 const scores=t=>{deg.fill(0);for(let i=0;i<E.length;i++)deg[E[i][(t>>i)&1]]++;};
 let end=0, pops={};
 for(let t=0;t<S;t++){scores(t);if(deg.every(x=>x===m)){ds[t]=0;Q[end++]=t;}}
 for(let j=0;j<end;j++)for(let i=0;i<E.length;i++){
   const t=Q[j]^(1<<i); if(ds[t]===255){ds[t]=ds[Q[j]]+1;Q[end++]=t;}
 }
 if(end!==S)throw Error("BFS incomplete");
 let t=0;
 for(let j=0;j<samples;j++){
   if(samples===S)t=j;else t=(Math.imul(t,1664525)+1013904223)&(S-1);
   scores(t);const D=deg.reduce((s,d)=>s+Math.max(0,d-m),0);
   const b=[...deg].map(d=>Math.abs(d-m));
   const B=E.map((p,i)=>((t>>i)&1)?[p[1],p[0]]:p).filter(([u,v])=>deg[u]>m&&deg[v]<m);
   let M=0;
   function pack(i,k){if(i===B.length){M=Math.max(M,k);return;}
     pack(i+1,k);const [u,v]=B[i];if(b[u]&&b[v]){
       b[u]--;b[v]--;pack(i+1,k+1);b[u]++;b[v]++;
     }}
   pack(0,0);
   if(ds[t]!==2*D-M)throw Error("distance");
   if(n===5&&D===1)pops[ds[t]]??=t;
 }
 return [n,end,samples,pops];
}
const result=[check(3,8),check(5,1024),check(7,8192)];
if(result[1][3][1]===undefined||result[1][3][2]===undefined)throw Error("fixtures");
return result;
```
