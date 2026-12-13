# A203069 and the 64-row additive seam: small greedy jumps do not localize repairs

**Exact finite bridge.** Relabel the 64 binary addresses by 0,…,63. List the integers 1,…,64 in their order of occurrence in the [odd-composite greedy permutation A203069](https://oeis.org/A203069), then subtract one. In this order the largest consecutive numerical jump is 11. Nevertheless, if a bad comparison is permitted only up to bandwidth w in this order, the 64-row additive seam is:

* **infeasible** at w<=16;
* feasible from **w=17**, with minimum **224 bad comparisons** for every 17<=w<=26.

Therefore a hypothetical improvement on 224 in the unrestricted bracket [216,224] must contain a bad comparison spanning **at least 27 positions** in this arithmetic order. The bandwidth computation alone does not improve the unrestricted lower bound; the [separate unrestricted theorem](https://github.com/eliottcassidy2000/abstract-structures/blob/d58609aa2a9cc8085690b3619314a679f8d6d2f8/matrix-tournament/additive-seam-64-clique-geometry-218.md) has since shown 224 is exact and classified the optimum masks. In the natural numeric order the least feasible width is seven: the ordinary eight-fiber pullback gives that width, and the separated balanced six-set of addresses (0,7,14,21,32,60) forces an error at width six. Small consecutive jumps and small repair bandwidth are genuinely different.

## Why the number-theoretic ordering is well defined

Starting at 1, always choose the smallest unused integer whose sum with the previous term is odd and composite. For any previous term there is one residue class modulo six yielding opposite parity and a multiple of three. With the possible sum 3 excluded, a candidate in that class is available below 3n+12 at step n, since at most floor((n−1)/2) numbers of the required parity have already been used.

If some m were never chosen, every same-parity choice larger than m would have a predecessor v with m+v prime: m was a smaller unused option and its sum was odd, and if it were composite the algorithm would not skip m. The predecessors are all distinct. Among n terms there would be n/2−O(m) such choices, yet all m+v<=m+3n+12, which is incompatible with the zero density of primes. Thus every positive integer appears once. The same counting gives an independent soft displacement bound |a(n)−n|<=2π(6n+24)+2, by counting skipped smaller unused candidates for upward displacement, or earlier chosen larger same-parity numbers for downward displacement. This bound is not a proof of the reported sharp constant 8; the 64-address calculation does not rely on it.

## Repair bandwidth as a linear certificate

For addresses P[i],P[j], a good comparison is (ell_i+ell_j)(P[i] XOR P[j])=1. Fix every comparison outside bandwidth w to be good and eliminate over F2. At w=16 the augmented system is inconsistent, while at w=17 it has solutions. Map the affine solution space to the **comparison error masks**, rather than enumerating the many covector assignments with the same mask. The dimension and exact minimum in that fiber are:
```
w          17 18 19 20 21 22 23 24 25 26
dimension   1  1  2  3  4  4  4  8 12 18
min errors 224 at every listed width
# min masks 2  2  4  8 15 15 15 15 15 15
```
The w=26 exhaustion covers 2^18 masks, not a sample. This is the separation between a greedy process governed by local primality tests and the seam, where XOR-labeled compatibility across many rows can require genuinely long interactions.

```js
function oddComposite(x){if(x<9||x%2===0)return false;for(let p=3;p*p<=x;p+=2)if(x%p===0)return true;return false;}
function A203069(n){const S=new Set([1]),p=[1];let k=1;const clip=[0];while(clip.length<n){let x=1;while(S.has(x)||!oddComposite(k+x))x++;S.add(x);p.push(x);k=x;if(x<=n)clip.push(x-1);}return clip;}
function sixes(P,gap){
 const res=[];function visit(j,S,x){if(S.length===5){const v=P.indexOf(x);if(v>=j)res.push([...S,v]);return;}
 for(let y=j;y+(5-S.length)*gap<P.length;y++)visit(y+gap,S.concat(y),x^P[y]);
 }visit(0,[],0);return res;
}
function solveBand(P,w){
const piv=new Map(),n=P.length,all=[];
for(let i=0;i<n;i++)for(let j=i+1;j<n;j++){
 const g=P[i]^P[j];let row=(BigInt(g)<<BigInt(6*i))^(BigInt(g)<<BigInt(6*j));all.push([row,i,j]);if(j-i<=w)continue;
 let b=1;
 while(row){const p=row&-row;if(!piv.has(p)){piv.set(p,[row,b]);break;}const[o,z]=piv.get(p);row^=o;b^=z;}
 if(!row&&b)return null;
}
const words=[0n],free=[];for(let j=0;j<6*n;j++){const p=1n<<BigInt(j);if(!piv.has(p))free.push(p);}
function parity(x){let p=0;while(x){p^=1;x&=x-1n;}return p;}
const pivs=Array.from(piv).sort((a,b)=>a[0]>b[0]?-1:1);
function lift(w,c){for(const[k,[r,b]]of pivs)if((c*b)^parity(w&r))w|=k;return w;}
const one=lift(0n,1);const bits=x=>all.reduce((s,[v],i)=>s|(BigInt(parity(x&v))<<BigInt(i)),0n);
const nPiv=new Map();
for(const f of free){let v=bits(lift(f,0));while(v){const q=v&-v;if(!nPiv.has(q)){nPiv.set(q,v);break;}v^=nPiv.get(q);}}
return {rank:piv.size,maskDim:nPiv.size,error:bits(one)^((1n<<BigInt(all.length))-1n),basis:[...nPiv.values()],all};}
function spectrum(S){
 const T=Array(64).fill(0),pop=w=>{w-=(w>>>1)&0x55555555;w=(w&0x33333333)+((w>>>2)&0x33333333);return ((((w+(w>>>4))&0x0f0f0f0f)*0x01010101)>>>24);};
 function lanes(x){return Int32Array.from(T,(_,j)=>Number((x>>BigInt(32*j))&0xffffffffn));}
 const v=lanes(S.error),B=S.basis.map(lanes);
 let hw=0;for(const i of v)hw+=pop(i);
 let best=hw,count=1;
 for(let it=1;it<(1<<B.length);it++){
  const row=B[31-Math.clz32(it&-it)];
  for(let j=0;j<row.length;j++)if(row[j]){hw-=pop(v[j]);v[j]^=row[j];hw+=pop(v[j]);}
  if(hw<best){best=hw;count=1;}else if(hw===best)count++;
 }return [best,count];
}
const P=A203069(64);
if(Math.max(...P.slice(1).map((x,j)=>Math.abs(x-P[j])))!==11)throw Error("jump");
if(solveBand(P,16)!==null)throw Error("width-sixteen obstruction");
const out=[];
for(let w=17;w<=26;w++){const S=solveBand(P,w);if(!S)throw Error("not feasible");out.push([S.maskDim,...spectrum(S)]);}
if(String(out)!=="1,224,2,1,224,2,2,224,4,3,224,8,4,224,15,4,224,15,4,224,15,8,224,15,12,224,15,18,224,15")throw Error(String(out));
```

## Exact displacement to an optimal block order: six

The [complete unrestricted equality classification](https://github.com/eliottcassidy2000/abstract-structures/blob/d58609aa2a9cc8085690b3619314a679f8d6d2f8/matrix-tournament/additive-seam-64-clique-geometry-218.md) shows that every 224-error graph consists of the eight cosets of a three-dimensional binary address subspace. An ordering realizes bandwidth seven for such a mask exactly when each coset occupies one consecutive eight-place block.

Starting from the restricted A203069 order, the least maximum displacement needed to reach **any** such block order is exactly **six positions**. To see the upper bound, use the kernel {0,1,2,3,4,5,6,7}, order its cosets by the natural numeric blocks, and keep the greedy order of members within each coset. Their respective maximum displacements are (4,6,2,5,2,0,3,6).

If five positions were sufficient, the original maximum span of each coset would be at most 7+2·5=17. Enumerating the 1395 three-spaces leaves only two kernels at that bandwidth: {0,1,2,3,4,5,6,7} and {0,1,6,7,8,9,14,15}. For either fixed coset and target block, order-preserving matching minimizes the maximum displacement: uncrossing two assignments on a line never raises it. In the first candidate kernel the coset containing address 8 requires displacement at least six to fit *any* block. In the second candidate the coset containing address 16 requires at least nine. Hence five is impossible. This is a distance between the greedy permutation and optimal repair layouts, not a restatement of the permutation's own displacement from natural order.

The following short add-on to the replay checks the kernel and block figures:
```js
const pos=P.map((_,x)=>P.indexOf(x)), seen=new Set(), viable=[];
for(let a=1;a<64;a++)for(let b=a+1;b<64;b++)for(let c=b+1;c<64;c++){
 const K=[0,a,b,c,a^b,a^c,b^c,a^b^c].sort((x,y)=>x-y), key=String(K);
 if(K[1]===0||seen.has(key))continue;
 seen.add(key);
 if(pos.every((p,x)=>K.every(v=>Math.abs(p-pos[x^v])<=17)))viable.push(K);
}
function cost(K,x,j){
 const p=K.map(v=>pos[x^v]).sort((a,b)=>a-b);
 return Math.max(...p.map((s,i)=>Math.abs(s-(j*8+i))));
}
if(seen.size!==1395||String(viable)!=="0,1,2,3,4,5,6,7,0,1,6,7,8,9,14,15")throw Error("kernel census");
const slots=Array.from({length:8},(_,i)=>i);
if(String(slots.map(i=>cost(viable[0],8*i,i)))!=="4,6,2,5,2,0,3,6")throw Error("upper");
if(Math.min(...slots.map(i=>cost(viable[0],8,i)))!==6||Math.min(...slots.map(i=>cost(viable[1],16,i)))!==9)throw Error("lower");
```
