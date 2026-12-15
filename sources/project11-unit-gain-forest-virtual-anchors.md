# Unit-gain reads: exact precision by a forest of virtual anchors

**PROVED for a supplied marked chart.** This extends the [two-threshold signless test](https://github.com/eliottcassidy2000/absolute-shtuka/blob/285111dc14e0b8a481391dd2948476485356a249/sources/project11-signless-surplus-reads-two-threshold-precision.md) and the [named square-minor guards](https://github.com/eliottcassidy2000/absolute-shtuka/blob/ecd2ae8e016a5aac6fa27af0c180a71840fad196/sources/weil-graph-edge-guards-and-ferrers-fiber-erasure.md). The [residue-tree precision atlas](https://github.com/eliottcassidy2000/abstract-structures/blob/main/concepts/residue-tree-precision/README.md) keeps collision loss separate from a physical read. The graph below separates those too: the depth of a read is not the depth of the anchor it creates.

On a finite multigraph take variables X_v in Z_p. An oriented edge e:u→v reads X_v−g_e X_u modulo p^{t_e}, with known unit g_e. A singleton at v reads X_v modulo p^{a_v}. Depth zero means no information. Reverse an edge using the inverse gain. Extra local constraints X_v∈p^{b_v}Z_p are simply singleton reads known to be zero. A common application is X_v=p^{b_v}x_v after normalizing a separable scale; recovering x_v mod p^q then asks for X_v mod p^{b_v+q}.

**Rule.** Choose any maximum spanning forest F, using read depths t_e. For a nonforest edge e:u→v, multiply the oriented gains on its unique forest path u→v, obtaining h_e. Put a virtual singleton at u of depth
```
a_e = max(0, t_e − v_p(h_e−g_e)).
```
A zero difference gives depth zero. Apart from replacing all nonforest edges by these virtual singletons, keep the forest edges and original singletons. The exact recoverable depth at vertex v is the maximum over all singleton marks s of
```
min(depth(s), minimum edge depth on the forest path s→v).
```
Ignore other components, take the empty path's bottleneck as infinity, and use zero for an empty maximum. Only truncated gains are needed: h_e and g_e need to be compared modulo p^{t_e}.

**Proof.** Work first with differences of two inputs having the same transcript. Their edge equations are homogeneous. By the maximum forest exchange property, every forest edge on the path for e has depth at least t_e; otherwise replace that forest edge by e. Thus the forest equations imply X_v=h_e X_u mod p^{t_e}. The extra equation is then equivalent to (h_e−g_e)X_u=0 mod p^{t_e}, exactly the asserted anchor. This identifies the full ambiguity subgroup, not just its rank. Each anchor propagates along a forest path at its bottleneck because all gains are units.

For sharpness at a desired depth q, remove forest edges of depths less than q. If v's component has no anchor of depth at least q, set X_v=p^{q−1}, propagate it using actual unit gains along the component tree, and set all other variables to zero. This vanishes in every anchor and edge read: inside the component all edge equations are exact, and on its boundary the depth is at most q−1. It is a genuine ambiguity at v. This also proves independence of the forest tie-breaking. For a nonzero transcript, the same elimination substitutes forest offsets into each remaining edge; the resulting scalar anchor has the same depth whenever the transcript is consistent.

**Hostile example.** At p=2, take the oriented four-cycle with edge gains 1,1,1,3 and depth 3 on every edge. It recovers all four variables mod 4 because its return differs from 1 by valuation 1, despite the underlying graph being bipartite. A fifth vertex joined to it by a depth-1 gain-1 edge is recoverable mod 2 only. Setting all gains to 1 kills all five guarantees without changing the graph or acquired depths. For the signless chart all gains are −1, so even cycles are inert and odd cycles pay exactly v_p(2), as expected. In a fixed signed-difference chamber only these ±1 gains can occur; this says nothing about which chamber is chosen by actual prime heights. Likewise this is an observer theorem, not an identification of the released Lean frame or construction of an absolute shtuka.

## Exact finite replay

1,300 seeded small banks checked against enumeration of the complete ambiguity subgroup modulo the maximum read depth; the five-vertex example gives depths [2,2,2,2,1].

```js
function check(p,n,edges,anchors){
 const parent=Array.from({length:n},(_,i)=>i), F=Array.from({length:n},()=>[]), C=[];
 const root=i=>{while(parent[i]!==i)i=parent[i];return i;};
 const E=[...edges].sort((a,b)=>b[3]-a[3]);
 const mod=(a,m)=>(a%m+m)%m;
 for(const [u,v,g,t] of E){
  const a=root(u),b=root(v);
  if(a!==b){parent[b]=a;F[u].push([v,g,t,1]);F[v].push([u,g,t,-1]);}
  else C.push([u,v,g,t]);
 }
 const od=[...anchors], max=Math.max(0,...edges.map(e=>e[3]),...anchors.map(a=>a[1])), M=p**max;
 function walk(u,m,d,fn,parent=-1){
  fn(u,m,d);
  for(const [v,g,t,s] of F[u])if(v!==parent){
   let gg=g;if(s<0){gg=0;for(let i=0;i<M;i++)if(mod(i*g,M)===1%M){gg=i;break;}}
   walk(v,mod(m*gg,M),Math.min(d,t),fn,u);
  }
 }
 for(const [u,v,g,t] of C){
  let h=0;walk(u,1,max,(x,m)=>{if(x===v)h=m;});
  let k=0;while(k<t&&mod(h-g,p**(k+1))===0)k++;
  od.push([u,t-k]);
 }
 const pred=Array(n).fill(0),actual=Array(n).fill(max);
 for(const [u,t] of od)walk(u,1,t,(x,_,d)=>{pred[x]=Math.max(pred[x],d);});
 const val=v=>{let k=0;while(k<max&&v%p**(k+1)===0)k++;return k;};
 for(let j=0;j<M**n;j++){
  let z=j;const x=Array.from({length:n},()=>{const v=z%M;z=Math.floor(z/M);return v;});
  if(edges.some(([u,v,g,t])=>(x[v]-g*x[u])%p**t!==0)||anchors.some(([u,t])=>x[u]%p**t!==0))continue;
  for(let i=0;i<n;i++)actual[i]=Math.min(actual[i],val(x[i]));
 }
 if(pred.some((a,i)=>a!==actual[i]))throw Error(JSON.stringify({p,edges,anchors,pred,actual}));
 return pred;
}
let seed=532857;const rand=m=>{seed=(Math.imul(seed,1664525)+1013904223)>>>0;return (seed>>>12)%m;};
for(let k=0;k<1300;k++){
 const p=k%3===0?3:2,n=2+rand(p===3?2:3),s=p===3?2:3,E=[],A=[];
 for(let i=0;i<n;i++){
  if(rand(4)===0)A.push([i,rand(s+1)]);
  for(let j=i+1;j<n;j++)for(let c=0;c<2;c++)if(rand(c?4:2)===0){
   let g;do g=1+rand(8);while(g%p===0);
   E.push([i,j,g,rand(s+1)]);
  }
 }
 check(p,n,E,A);
}
console.log(1300,check(2,5,[[0,1,1,3],[1,2,1,3],[2,3,1,3],[3,0,3,3],[3,4,1,1]],[]));
```
