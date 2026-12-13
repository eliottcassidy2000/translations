# Three tournament spectra: colored lines, triangles, and reachability topology

[Atlas context: physical blue and black lines](https://github.com/eliottcassidy2000/math/commit/41f16cbeb2be2100bd6a1aeac81815919773a395). Fix a Hamiltonian path 0→1→⋯→n−1. A physical line pairs a tiling with the complement of all its **chords**, leaving the path edges fixed. The line is blue if the tiling is fixed by reflecting chord positions, black otherwise. This is not a single-arc flip.

## Topology sees a star; triangles see a longer walk

Give the vertices the partition topology whose open sets are unions of strongly connected components. The transitive tournament gives the discrete topology, a strongly connected tournament the indiscrete topology. The finer reachability Alexandrov topology takes as opens the forward-closed sets: a transitive tournament has its chain topology, not the discrete topology. Both definitions retain different information; the term “reachability topology” by itself should not conflate them.

**Every physical line touches indiscrete.** The outer chord (0,n−1) is flipped, and whichever endpoint directs it backward contains the spanning directed cycle. Consequently no physical line directly connects two non-indiscrete partition topologies. In the fixed-path chart every permissible ordered SCC partition is attainable: its parts are consecutive intervals, each of size 1 or at least 3 (a two-vertex tournament is not strong); from the transitive chart, flip the closing chord inside each nontrivial desired block. This coarsens the partition monotonically in the **single-arc** graph and requires precisely one backward chord per nontrivial block for this target partition. On physical lines, by contrast, strictly coarsening walks cannot take two steps in this topology.

Let C3 denote the directed triangle count and d_i the original outdegrees. If T' is the other endpoint of the physical line, then
```
C3(T')−C3(T) = d_0−d_(n−1)−1 .
```
A triangle with no path edges is just reversed, so its cyclic status is fixed. For triples having one path edge i→i+1 and another vertex w, the cyclic indicator changes by A(i,w)−A(i+1,w), where A is the 0/1 adjacency matrix. Sum this expression over all path edges and all other w to get d_0−d_(n−1)−(n−1). A consecutive triple was counted twice: if its closing forward bit is y, the naive contribution is 2(y−1), whereas the actual change is 2y−1. Correcting the n−2 consecutive triples proves the formula. Consequently each physical jump has absolute size at most n−2; the line out of the transitive class jumps exactly n−2 triangles and reaches indiscrete immediately.

Blue reflection implies d_0+d_(n−1)=n−1, so its triangle jump is 2d_0−n. In odd size **no blue physical line is triangle-neutral**. Any odd-order regular tournament, independent of line color, loses exactly one triangle on every outgoing line. Color is not itself a sign of cyclicity gain; the same line can be traversed in both directions. The transitive class has just one outgoing line and it is blue, so a black-only walk cannot leave it.

## By single-arc moves there is a weakly monotone spectrum

For an individual reversal of u→v the change is d_u−d_v−1, from C3=C(n,3)−sum C(d_i,2). Any nontransitive board has some arc with d_u<=d_v (otherwise all arcs descend strictly in score order), and flipping it strictly decreases the triangle count. Hence every board lies on a strictly increasing single-arc path from a transitive board.

Conversely, if largest and smallest scores h,l differ by at least two, choose vertices u,v realizing them. If u→v, reverse it for a strict increase. Otherwise there is w with u→w→v, since otherwise v would beat every outneighbor of u as well as u. If either of these two arcs has forward score drop at least two, reverse it. If not, both score drops are one. Reverse u→w as a neutral move, then reverse w→v (w now has score h) for a strict increase. Iterate until all scores differ by at most one; this minimizes the convex sum of C(d_i,2) and maximizes C3. The plateau step is sometimes necessary: the five-vertex board L→H→C3→L, with the third block a cyclic triple, is neither globally maximal nor able to increase strictly in one move.

## Small exact walks on the literal colored quotient

Enumerate the fixed-path chord cube and its complement pairs, retaining the physical color, then identify endpoints up to isomorphism. At size six, strictly triangle-increasing walks using either color visit 31 classes from transitive and reach **all five** maximum classes. Blue-only strict walks visit seven classes and reach only three maxima. At size seven the corresponding counts are 330 visited and all three maxima, versus 36 visited and all three maxima for blue only. These are finite results, not an all-order assertion of colored accessibility.

## A finite-resolution route to standard topology

For a separate, literal topology comparison, use half-open dyadic interval partitions of the real line in two grids: the usual grid, and its translate by 1/3. For each grid, taking the join of its nested partition topologies gives a topology finer than the Euclidean topology. **Their intersection is exactly the standard Euclidean topology.** At any x, at least one grid has x in the interior of its cell at every scale (the two sets of grid endpoints are disjoint). If a set is open in both refinements, in that grid it contains a cell around x and hence an ordinary neighborhood. Conversely, sufficiently small cells lie inside any ordinary open neighborhood. The standard topology here is the part common to two refinements, between trivial and discrete; no homeomorphism between a finite tournament chart and the real line is asserted.

### Exact finite replay

```js
function run(n){
 const m=n*(n-1)/2,I=Array.from({length:n},()=>Array(n).fill(0)),E=[];
 for(let i=0;i<n;i++)for(let j=i+1;j<n;j++){I[i][j]=E.length;I[j][i]=E.length;E.push([i,j]);}
 const maps=[];
 function perm(P,L){if(L.length){for(let v of L)perm(P.concat(v),L.filter(x=>x!==v));return;}
  let B=0,A=new Int32Array(m);for(let k=0;k<m;k++){let[i,j]=E[k],u=P[i],v=P[j];A[k]=1<<I[u][v];if(u>v)B^=A[k];}
  maps.push([A,B]);}
 perm([],Array.from({length:n},(_,i)=>i));
 const ids=new Uint32Array(1<<m);
 function id(w){if(ids[w])return ids[w]-1;let best=1<<m,seen=[];
 for(const [A,B]of maps){let y=B,x=w;while(x){const bit=x&-x;y^=A[31-Math.clz32(bit)];x^=bit;}best=Math.min(best,y);seen.push(y);}
 for(const x of seen)ids[x]=best+1;return best;}
 const out=new Map(),rank=new Map(),degs=w=>{let d=Array(n).fill(0);for(let k=0;k<m;k++)d[w>>k&1?E[k][0]:E[k][1]]++;return d;};
 const base=E.reduce((v,[i,j],k)=>v|(j===i+1?1<<k:0),0),chords=E.map(([i,j],k)=>j>i+1?k:-1).filter(k=>k>=0),co=(1<<m)-1^base;let blue=0,neutral=[0,0];
 function C(w){let d=degs(w);return n*(n-1)*(n-2)/6-d.reduce((s,x)=>s+x*(x-1)/2,0);}
 for(let t=0;t<(1<<chords.length);t++){if(t&1)continue;let w=base;for(let k=0;k<chords.length;k++)if(t>>k&1)w^=1<<chords[k];
  const u=id(w),v=id(w^co),col=chords.every(k=>{const[i,j]=E[k];return (w>>k&1)===(w>>I[n-1-j][n-1-i]&1);})?0:1;
  if(col===0)blue++;if(!rank.has(u))rank.set(u,C(w));if(!rank.has(v))rank.set(v,C(w^co));if(rank.get(u)===rank.get(v))neutral[col]++;
  const d=degs(w);if(rank.get(v)-rank.get(u)!==d[0]-d[n-1]-1)throw Error("triangle jump");
  if(!out.has(u))out.set(u,[]);if(!out.has(v))out.set(v,[]);out.get(u).push([v,col]);out.get(v).push([u,col]);
 }
 const root=id((1<<m)-1),limit=Math.max(...rank.values());
 function reach(strict,col=null){const S=new Set([root]),Q=[root];for(let j=0;j<Q.length;j++){const x=Q[j];for(const [y,c]of out.get(x))if((col===null||col===c)&&!S.has(y)&&rank.get(y)-rank.get(x)>=(strict?1:0)){S.add(y);Q.push(y);}}
 return [S.size,[...S].filter(x=>rank.get(x)===limit).length,Math.max(...[...S].map(x=>rank.get(x)))];}
 return {n,iso:rank.size,blue,neutral,limit,maxclasses:[...rank.values()].filter(x=>x===limit).length,strict:reach(true),weak:reach(false),blueStrict:reach(true,0),blueWeak:reach(false,0)};
}
const out=[3,4,5,6,7].map(run);
if(JSON.stringify(out.map(r=>[r.n,r.strict,r.blueStrict]))!==JSON.stringify([[3,[2,1,1],[2,1,1]],[4,[2,1,2],[2,1,2]],[5,[6,1,5],[5,1,5]],[6,[31,5,8],[7,3,8]],[7,[330,3,14],[36,3,14]]]))throw Error(JSON.stringify(out));
```
