# A203069 Bernoulli wheel at saturation: exact densities and the first deletion response

In the [periodic Bernoulli wheel control](https://github.com/eliottcassidy2000/math/blob/ef411b71d0964046270c71845892d9e345cebb3d/research/a203069_periodic_bernoulli_wheel_rational_blindness_20261213.md), an eligible odd sum is coprime to 105 and independently blocks with probability p. D_H is the density of missed blockers and D_U the density of all missed odd sums. The saturated wheel p=1 has a unique 105-step orbit in the state observed at a fixed phase. Each period misses 12 blockers and 18 sums. Writing ε=1−p, the expansion at saturation is
```
D_H(1−ε) = 4/35 − (8/35) ε + O(ε²).
D_U(1−ε) = 6/35 + (2/21) ε + O(ε²).
```
Thus deleting a small random fraction of blockers near saturation raises the density of **all** unread sums while lowering the density of unread blockers. This is about the controlled wheel, not the actual primes.

## State certificate

Use the [sharp width certificate](https://github.com/eliottcassidy2000/math/blob/d8dd131d0782519de8222ce4be5daaf051701f2d/05-knowledge/results/a203069-sharp-window-and-isolated-prime-displacements.md), which covers arbitrary consistent wheel-eligible blockers beyond the exact prefix. Before step n, the occupancy mask k covers positions n−8 to n+8, the previous displacement d is relative to n−1, and the tested mask t covers the 17 odd sums 2n−17 to 2n+15. To test candidate n+e, where e is even, use tested-mask index (16+d+e)/2. Mark every tested bit, accept the first composite, and shift the two masks. The retired lowest bit counts as missed iff it was not tested.

At phase n=0 mod 105, there must be four occupied labels of each parity in [n−8,n+7]: the earlier prefix is filled and the chosen sequence alternates parity. The last output must be marked there unless it is n−9, already in the prefix. The enumeration tries all 24,500 such possibilities with t=0, a harmless simplification because tested flags do not affect choices on a fixed feed and all initial flags are forgotten in at most 17 steps. Reject trajectories that leave the certified width or fail to fill the oldest label; the width certificate means this cannot reject an actual state. The 9,293 survivors all map in one saturated period to (447,0,63). There the 105-step counts are (12,18).

Starting on this orbit, delete each of the 48 eligible sites in one period of admissions separately, and continue through four periods. Each deletion reaches the same terminal state as the clean orbit, so there is no uncounted tail. Summing the 48 net count changes gives (−24,+10). For the linear response, a sufficiently long fixed lookback window consisting of saturated admissions washes out the incoming state after the input window flushes and one saturated period runs. In particular for a local reward, the chance of two or more deletions in such a fixed lookback is O(ε²). If there is exactly one, its contribution is the single-deletion response, with no dependence on the state before the lookback. To see this also when the lone deletion is near the start, take the lookback long enough to have a full saturated synchronizing period after that deletion and before the reward. Averaging over 105 phases sums the single-deletion impulses and divides by 105. Equivalently the phase transition matrix at ε=0 has one absorbing phase-state after flushing, so its normalized stationary law is analytic there.

## Replay
```js

const period=105, mod=(a,b)=>((a%b)+b)%b, on=s=>s%3!==0&&s%5!==0&&s%7!==0;
function tick(n,k,p,t,flip=-1){
 const base=2*n-17;let out=null;
 for(let d=-8;d<=8;d+=2){
  if(k>>>(d+8)&1)continue;
  const j=(16+p+d)/2,s=base+2*j;
  if(j<0||j>16||j%1)throw Error('bad coordinate');
  t|=1<<j;
  if(on(s)&&s!==flip)continue;
  k|=1<<(d+8); out=d;break;
 }
 if(out===null||!(k&1))return null;
 const U=1-(t&1),H=U*Number(on(base)&&base!==flip);
 return [k>>>1,out,t>>>1,H,U];
}
function next(n,st,flip=-1){return tick(n,st[0],st[1],st[2],flip);}
function trace(start,N,st,flip=-1){let H=0,U=0;for(let i=start;i<start+N;i++){st=next(i,st,flip);if(!st)return null;H+=st[3];U+=st[4];}return [st.slice(0,3),H,U];}
const initial=[255,0,255],n0=210;
const ref=trace(n0,4*period,initial);
const base=trace(n0,period,ref[0]);
if(base[0].join()!==ref[0].join())throw Error('not period');
const counts=[0,0],profiles={};
for(let s=2*n0+17;s<2*n0+17+2*period;s+=2)if(on(s)){
 const X=trace(n0,4*period,base[0],s),Y=trace(n0,4*period,base[0]);
 if(X[0].join()!=Y[0].join())throw Error('flip no reset');
 const t=[X[1]-Y[1],X[2]-Y[2]];
 counts[0]+=t[0];counts[1]+=t[1];profiles[t]=(profiles[t]||0)+1;
}
let images=new Set(),nvalid=0,fail=0;
const pop=x=>{let z=0;while(x){x&=x-1;z++;}return z;};
for(let k=0;k<1<<16;k++){
 if(pop(k&0x5555)!==4||pop(k&0xaaaa)!==4)continue;
 // Before n has already chosen 8 window labels; n+8 cannot have been chosen.
 for(let p=-8;p<=8;p+=2){
  if(p>-8&&!(k>>>(p+7)&1))continue;
  nvalid++;
  const x=trace(n0,period,[k,p,0]);if(!x){fail++;continue;}
  images.add(x[0].join());
 }
}
if(JSON.stringify([base,counts,nvalid,fail,[...images]])!==
 JSON.stringify([[[447,0,63],12,18],[-24,10],24500,15207,["447,0,63"]]))throw Error("certificate");
console.log({base,counts,profiles,nvalid,fail,images:[...images]});
```
