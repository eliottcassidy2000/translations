# A203069 saturated wheel: quartic coefficients and phase-growth bound

With ε=1−p in the independent Bernoulli 3,5,7 wheel, the fourth-order terms per 105 odd sites are **+1214ε⁴** for missed blockers and **−3390ε⁴** for all missed sums. Concretely,
```
105 D_H(1−ε) = 12 − 24ε + 78ε² − 383ε³ + 1214ε⁴ + O(ε⁵);
105 D_U(1−ε) = 18 + 10ε − 78ε² + 518ε³ − 3390ε⁴ + O(ε⁵).
```
The [uniform saturated reset](https://github.com/eliottcassidy2000/translations/blob/5f52ec295c5a8379bd13132a6254d0da8c701326/greedy-integer-permutations/saturated-wheel-fast-reset-higher-response.md) lets one anchor at one of the 48 admission phases and require every gap to be at most 63. At order four there are 1,132,849 candidates, 6,533 nonzero mixed differences, and a latest nonzero endpoint separation of 73 steps. The existing mathematical argument for Taylor coefficients applies unchanged. These are controlled inputs, not primes.

## A rational bound on the connected series

Let A be the 48×48 matrix on eligible admission phases, with edge s→t precisely if the forward cyclic gap is between 1 and 63. Since 63<105, there is no multiplicity from a second possible lift. Then the number of connected anchored candidates at order k is exactly the sum of the entries of A^(k−1). The strictly positive integer vector v=A^10·1 satisfies 1000 A v≤28685 v coordinatewise. Thus the count grows at most geometrically with base 28.685, not 30; apply the inequality iteratively and dominate the all-ones vector by a multiple of v. As each Boolean difference has absolute size O(k·2^k), the absolute convergence disk contains **|ε|<100/5737**. This is a lower bound on the radius, not a located pole.

## Replay

The coefficient check takes longer than the first three orders. Use the [63-step standalone certificate](https://github.com/eliottcassidy2000/translations/blob/5f52ec295c5a8379bd13132a6254d0da8c701326/greedy-integer-permutations/saturated-wheel-fast-reset-higher-response.md) for the allowed reset horizon. When combining that note's two JavaScript fences in a single script, place its second fence inside braces to avoid a repeated local name.

```js

const P=105, eq=(a,b)=>a[0]===b[0]&&a[1]===b[1]&&a[2]===b[2]&&a[3]===b[3];
const elig=s=>s%3!==0&&s%5!==0&&s%7!==0, enter=Array.from({length:P},(_,n)=>elig(2*n+17));
function step(n,X,del=false){let [k,d,b,t]=X;
 for(let i=0;i<9;i++)if(!(k>>>(2*i)&1)){
  const bit=1<<(d+i);t|=bit;if(b&bit)continue;
  k|=1<<(2*i);if(!(k&1))throw Error('hole');
  const U=1-(t&1);return [k>>>1,i,(b>>>1)|((enter[n]&&!del)?65536:0),t>>>1,U*(b&1),U];
 }throw Error('escaped');
}
let B=0;for(let i=0;i<17;i++)if(elig(403+2*i))B|=1<<i;
const orbit=[[447,4,B,63]];for(let p=0;p<P;p++)orbit.push(step(p,orbit[p]));
if(!eq(orbit[P],orbit[0]))throw Error('period');
const cache=new Map();
function profile(X){
 const key=[X[0]%P,...X.slice(1).map(x=>x-X[0])].join();
 if(cache.has(key))return cache.get(key);
 let S=orbit[X[0]%P],j=0,H=0,U=0,start=X[0],last=X.at(-1);
 for(let n=start;n<last+316;n++){const p=n%P;
  S=step(p,S,n===X[j]);if(n===X[j])j++;
  H+=S[4]-orbit[p+1][4];U+=S[5]-orbit[p+1][5];
  if(n>=last&&eq(S,orbit[p+1])){const z=[H,U,n+1-last];cache.set(key,z);return z;}
 }throw Error('reset');
}
const R=[0], results=[];
function* gen(k,A){
 if(A.length===k){yield A;return;}
 for(let s=A.at(-1)+1;s<A.at(-1)+R[A.length];s++)if(enter[s%P])yield*gen(k,[...A,s]);
}
for(let k=1;k<=4;k++){
 let H=0,U=0,nonzero=0,reach=R[k-1],max=0,N=0;
 for(let s=0;s<P;s++)if(enter[s])
 for(const A of gen(k,[s])){
  N++;let h=0,u=0;reach=Math.max(reach,profile(A)[2]);
  for(let b=1;b<1<<k;b++){const X=A.filter((_,i)=>b>>i&1), sign=(k-X.length)%2?-1:1;const z=profile(X);h+=sign*z[0];u+=sign*z[1];}
  H+=h;U+=u;if(h||u){nonzero++;max=Math.max(max,A.at(-1)-s);}
 }
 R.push(reach);results.push({k,H,U,nonzero,reach,max,N});cache.clear();
}
if(JSON.stringify(results)!=="[{\"k\":1,\"H\":-24,\"U\":10,\"nonzero\":40,\"reach\":64,\"max\":0,\"N\":48},{\"k\":2,\"H\":78,\"U\":-78,\"nonzero\":181,\"reach\":64,\"max\":51,\"N\":1377},{\"k\":3,\"H\":-383,\"U\":518,\"nonzero\":1116,\"reach\":64,\"max\":70,\"N\":39494},{\"k\":4,\"H\":1214,\"U\":-3390,\"nonzero\":6533,\"reach\":64,\"max\":73,\"N\":1132849}]")throw Error("quartic coefficients");
const phases=Array.from({length:105},(_,n)=>n).filter(n=>elig(2*n+17));
const A=phases.map(s=>phases.map(t=>{
 const d=(t-s+105)%105;return d>0&&d<=63;
}));
const mul=v=>A.map(row=>row.reduce((z,a,j)=>z+(a?v[j]:0n),0n));
let v=phases.map(()=>1n);
for(let i=0;i<10;i++)v=mul(v);
if(phases.length!==48||!mul(v).every((x,i)=>1000n*x<=28685n*v[i]))throw Error("positive certificate");
```
