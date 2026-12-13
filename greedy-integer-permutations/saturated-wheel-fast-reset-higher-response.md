# Saturated A203069 wheel: uniform 63-step reset and cubic response

In the independent 3,5,7 Bernoulli wheel, let ε be the probability of deleting an eligible blocker from saturation. Per 105 odd sites the series is
```
105 D_H(1−ε) = 12 − 24ε + 78ε² − 383ε³ + O(ε⁴)
105 D_U(1−ε) = 18 + 10ε − 78ε² + 518ε³ + O(ε⁴)
```
The linear and quadratic coefficients recover [the existing response](https://github.com/eliottcassidy2000/math/blob/36776190618bb9185a6db136cc3e09079230d63b/research/littlewood_a203069_saturated_wheel_response_20261213.md). The quadratic cancellation in their sum does not persist: the cubic sum is +135.

## Uniform reset from every allowed history

Start from the full query-state census in the linked quadratic replay (`certify().queue`, 4,826 states). Complete its unqueried eligible bits in the 17-site buffer in every possible way. Queried blocker and composite flags stay fixed; for the tested mask use their union. There are 108,224 such completions. From each completed state, permit only saturated admissions thereafter, and measure the time to equality with the saturated orbit at the same phase. It is at most 63 steps. The census retains the occupancy, previous displacement, blocker buffer and tested flags, so equality certifies literally identical future rewards. A maximizing completion has phase 58, occupancy 255, previous index 4, queried blocker mask 0, queried composite mask 255, and unqueried blocker mask 18432. This is an abstract wheel result, not a prime prediction.

Deletion times are admission steps. Immediately after a deletion the current state is one of the completed states. Hence two successive deletion times separated by at least 64 steps admit a saturated restart before the second. A finite set crossing this gap has additive count response, as does every subset split at the same cut. This cancels its mixed Boolean difference. The gap bound is independent of how many deletions came before it.

## Cubic table and convergence

Anchor the first deletion in one full phase period and enumerate eligible gaps below 64. For a set of deletions A, let F(A) be its pair of count differences from the saturated orbit through exact reset. Its weight is the alternating sum of F over all subsets. The cubic search has 39,494 anchored candidates, of which 1,116 have nonzero weight. The furthest nonzero endpoints are 70 sites apart. Summing gives (−383,+518). Taking a stationary expectation gives the Taylor coefficients by Boolean expansion on a sufficiently long fixed lookback window: at any fixed order k, a window with at most k deletions and sufficiently many periods contains a 63-step saturated reset. The probability of more than k deletions in that fixed window is O(ε^(k+1)). Phase averaging of local effects is equivalent to summing the anchored finite responses and dividing by 105.

The entire connected series converges absolutely for |ε|<1/60: a direct phase count gives at most 30 eligible offsets among the next 63 steps. Each k-deletion connected set affects O(k) rewards and its mixed weight is O(k·2^k), since each subset resets after its last deletion. There are at most 48·30^(k−1) anchored patterns. These bounds also justify passing the finite-window expectations through the series for real ε in that range. No assumption about actual prime tuples is used.

## Replay

For the all-state reset check, prepend just `certify()` from the linked Littlewood replay. The order-three coefficient replay does not require that helper once the uniform gap certificate is accepted.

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
for(let k=1;k<=3;k++){
 let H=0,U=0,nonzero=0,reach=R[k-1],max=0,N=0;
 for(let s=0;s<P;s++)if(enter[s])
 for(const A of gen(k,[s])){
  N++;let h=0,u=0;reach=Math.max(reach,profile(A)[2]);
  for(let b=1;b<1<<k;b++){const X=A.filter((_,i)=>b>>i&1), sign=(k-X.length)%2?-1:1;const z=profile(X);h+=sign*z[0];u+=sign*z[1];}
  H+=h;U+=u;if(h||u){nonzero++;max=Math.max(max,A.at(-1)-s);}
 }
 R.push(reach);results.push({k,H,U,nonzero,reach,max,N});cache.clear();
}
if(JSON.stringify(results.map(x=>[x.H,x.U,x.nonzero,x.reach,x.max,x.N]))!==JSON.stringify([
 [-24,10,40,64,0,48],[78,-78,181,64,51,1377],[-383,518,1116,64,70,39494]
]))throw Error("coefficient certificate");
console.log(results);
```

Append the following to the preceding replay (and prepend `certify()` as above) to check the 63-step bound:
```js
const queue=certify().queue;let R=0,arg=null,count=0;
for(const [n,k,d,pr,co] of queue){
 let open=0;for(let j=0;j<17;j++)if(elig(2*n-17+2*j)&&!((pr|co)>>j&1))open|=1<<j;
 let b=open;
 for(;;){let X=[k,d,pr|b,pr|co],j=0;
 while(!eq(X,orbit[(n+j)%105])){X=step((n+j)%105,X);j++;if(j>315)throw Error("reset");}
 count++;if(j>R){R=j;arg=[n,k,d,pr,co,b];}
 if(!b)break;b=(b-1)&open;
 }
}
if(R!==63||count!==108224)throw Error("completion census");
console.log({R,arg,count});
```
