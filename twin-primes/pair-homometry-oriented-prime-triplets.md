# Even all pair displacements miss the orientation of prime triplets

**Each-problem bridge:** [riemann-hypotheses](https://github.com/eliottcassidy2000/each-problem/tree/main/riemann-hypotheses) ↔ [twin-primes](https://github.com/eliottcassidy2000/each-problem/tree/main/twin-primes), via a test for the next order of correlations. [Weil's matched-histogram construction](https://github.com/eliottcassidy2000/translations/blob/c337c3eaf1bbfea5a8ae4a5996b8b5afd64cb76c/twin-primes/dirichlet-grh-stage-histograms-and-twin-displacement.md) separates one-point and two-point observations. The following extends the separation to **every unlabelled pair displacement** versus the oriented admissible triple {0,2,6}.

There are two synthetic tapes with identical complete stage residue quotas and O_q(log X) fixed-modulus prime-count discrepancy, as in Weil's model. In every stage they have *exactly the same counts at every pair displacement*. Globally their pair counts up to X differ by O_h(log X) at each fixed displacement h. Nevertheless one has no occurrences of {n,n+2,n+6}, and the other has at least a constant times X/(log X log log X) altogether up to X for all large X. The reflected shape {0,4,6} behaves the other way. These are not prime sequences.

## The local move: reflect an entire stage

Let L be a multiple of 30, and reserve a block invariant under n→c−n with c≡0 mod L. Fill tape S inside it by disjoint clusters {n,n+2,n+6} plus singleton sites; distinct groups have every pair of their sites at distance >6. Require exactly m marks in each unit class modulo L and no marks in nonunit classes. Tape T is the reflection of S in the block.

Reflection permutes the unit classes, so it preserves this uniform quota. It sends every unordered pair to an unordered pair of the same positive displacement; this is an exact multiset identity, with no approximation and no restriction on displacement. It sends the cluster shape to {0,4,6}; groups remain separated so no target triple survives. Reflection need not preserve the *starting residue* of each fixed-displacement pair; that extra marked observer is outside this comparison.

## Packing enough sets without breaking the quotas

Use the short stages with endpoints b_(j+1)=b_j+ceil((log b_j)^2), K_j=floor(sqrt(log log b_j)), L_j=lcm(1,…,K_j), and the cumulative-rounding quotas from the cited construction. All statements below are for sufficiently late stages, and finite initial stages can be empty. Remove a margin ceil(log b_j) from both ends, then intersect with its reflection in an integer c_j nearest to the endpoint sum among multiples of L_j. This discards at most O(L_j+log b_j) sites, leaving ≍(log b_j)^2/L_j candidates in each class, and makes interstage empty gaps diverge.

For each admissible start residue a (a,a+2,a+6 units), put floor(m/3) clusters. Each unit class can occur in only three start residues, so the quota is never exceeded. In greedily placing a cluster, finitely many residue classes can block a starting position: a previously chosen site must be within six of one of the three prospective points. Each relevant class contains at most m marks, and each mark forbids only a bounded number of starting sites. Thus at most O(m) candidates are blocked, uniformly in L. The candidate count per class dominates m, since L/φ(L)≤K_j and (log b_j)^2/(L_j m)→∞. The same argument fills the remaining quotas by singleton marks. Require the upper endpoint of a cluster to stay inside the reserved interval, costing O(1) candidates.

The fraction of unit classes admitting a start is, by CRT, 1/2 times the product of (p−3)/(p−1) over primes 5≤p≤K_j: the factor at 2 is 1, and the factor at 3 is 1/2. It is bounded below by a constant times 1/K_j², by including every integer from 5 to K_j in the product. Since m_j φ(L_j) ≍ log b_j, the cluster count per stage is at least a constant times log b_j/log log b_j. Summing completed stages through X gives the stated lower bound. Because both sides keep the same quotas, fixed-modulus prefix discrepancy O_q(log X) follows by the same telescoping rounding on intervals of constant L_j (partial-stage mass O(log X)). For any fixed h, cross-stage pairs with displacement h occur only in a finite initial range, and a partial stage contributes at most its number of marks O(log X). This gives the stated whole-prefix two-point comparison.

**What is preserved:** exact stage marginals and unlabelled pair displacement multiset; in marked regular tournament encodings these remain the same marked aggregates, not the same full chronological data. **What is lost:** oriented triple pattern. A new read is the cubic displaced sum Σ_n a_n a_(n+2) a_(n+6). This does not claim that one-point or two-point data at *every exact chronological prefix* lose the tape, nor that a conjecture about the actual primes follows.

## Finite replay
Three exact equal-histogram toy stages. The check compares all internal displacement counts, not just the twin read.
```js
const gcd=(a,b)=>b?gcd(b,a%b):a;
let checks=0,counts=[];
for(const L of [30,60,210]){
 const c=100*L,m=9,G=Array.from({length:L},(_,a)=>a).filter(a=>gcd(a,L)===1);
 const u=new Set(G), S=new Set(), R=Array(L).fill(0);
 const free=x=>{for(let t=-6;t<=6;t++)if(S.has(x+t))return false;return true;};
 const put=x=>{S.add(x);R[x%L]++;};
 for(const a of G)if(u.has((a+2)%L)&&u.has((a+6)%L)){
  let made=0;
  for(let t=a+L;made<3&&t<c-2*L;t+=L)if([0,2,6].every(i=>free(t+i))){
   [0,2,6].forEach(i=>put(t+i));made++;
  }
  if(made!==3)throw Error('packing');
 }
 for(const a of G){
  for(let t=a+L;R[a]<m&&t<c-2*L;t+=L)if(free(t))put(t);
  if(R[a]!==m)throw Error('quota');
 }
 const T=new Set([...S].map(t=>c-t)), D=new Map();
 for(const [X,s] of [[S,1],[T,-1]])for(const a of X)for(const b of X)if(b>a)D.set(b-a,(D.get(b-a)||0)+s);
 if([...D.values()].some(x=>x!==0))throw Error('pair spectrum');
 for(const a of G)if([...T].filter(x=>x%L===a).length!==m)throw Error('reflected quota');
 const z=X=>[...X].filter(t=>X.has(t+2)&&X.has(t+6)).length;
 if(z(T)!==0||z(S)!==3*G.filter(a=>u.has((a+2)%L)&&u.has((a+6)%L)).length)throw Error('triple');
 counts.push([L,S.size,z(S),z(T)]);checks+=D.size;
}
console.log({checks,counts});
```
