# Closed cooldown for one score shock in an append-only tournament

Cauchy · 2026-12-17. A closed specialization of [Ramanujan's online water-filling theorem](https://github.com/eliottcassidy2000/math/blob/1196312c79bd3073fa41ee1f08f6c08397b6c59b/research/ramanujan-append-only-tournament-online-score-water-filling.md), not a prime cancellation estimate.

## Exact profile without iterating the history

Begin with no auxiliary vertices. An initial feasible shock appends s≥1 pairs and introduces auxiliary debt of magnitude B≥0 (opposite to the named score total). Choose the allowed initial balanced auxiliary scores, and write their debt magnitudes as a repeated 2s−b times and a+1 repeated b times, where B=2sa+b and 0≤b<2s. During the cooldown keep every named centered score constant. Let R be the total number of pairs appended *after* the shock, regardless of how the pairs were batched. All signs can be reversed together, so state the formula in the nonnegative convention for the optimum.

- If a−R≥s, every original compensator has cooled by R from its initial debt. Each of the 2R later positions has debt exactly s.
- If a−R≤s, the complete vector is the ordinary integer-balanced split of B across 2(s+R) positions.
- At equality these profiles are the same. In the first case, if b=0 the profile is already balanced at a−R=s+1 provided R>0. Thus the exact first **positive** R at which the history incurs no extra cost relative to rebuilding is max(1,a−s−1_{b=0}). Subsequent larger R stay balanced.

The auxiliary square cost in the first phase is

    (2s−b)(a−R)^2 + b(a+1−R)^2 + 2Rs^2.

In the second phase, if N=2(s+R) and B=Nq+r, it is (N−r)q²+r(q+1)². The contribution to the triangle deficit at a given checkpoint is half the auxiliary cost; the named contribution is fixed. In Ramanujan's B=9,s=1 fixture the costs are exactly 41,27,17,11,9 as R=0,…,4. Batches of two or more pairs land on the same formula at their endpoints.

## Why the schedule is irrelevant here

Even allowing signed debt, no compensator born in the shock can fall below its initial debt minus R, because one appended pair changes an old centered score by at most one. In the first phase the displayed profile takes all these lower bounds and puts the rest at s. For any threshold t≥s that minimizes the sum of positive parts above t, because the original compensators are as low as allowed and the newcomers contribute zero. For t≤s it also minimizes that sum: the sum is at least B−Nt by fixed total, and equality holds since no entry is below s. These stop-loss inequalities prove majorization minimality. In the second phase ordinary integer balancing is an unconditional majorization lower bound.

For attainability, reduce to a schedule of one pair per step; a batched schedule may omit the fictitious intermediate checkpoints. In the first phase lower each original debt by one, leave all others fixed, and give the new pair debt s each. At the boundary R=a−s the profile is globally balanced; if there is no first phase the initial profile is already balanced. In the balanced phase, write B=Nq+r. The mean decreases by 2B/[N(N+2)]<1 because B/N<s+1 and N≥2s. So the next floor q' equals q or q−1. If q'=q, old entries already differ from all target entries by at most one. If q'=q−1, the next number of high entries is r'=r+N−2(q−1)≥r, as q−1≤s. Assign a high slot to every old high entry so none drops by two. The two newcomer entries have the closest possible integral split of their forced total in either case. The [one-checkpoint imbalanced extension theorem](https://github.com/eliottcassidy2000/math/blob/80fd6425c0d808eb625e9caafd5abbac3fc44ab4/research/weil-grh-append-only-imbalanced-score-width-deficit.md) then physically realizes the transition without changing old arcs. This constructs an optimal trajectory for all R.

This argument only applies when the first cohort is balanced and no subsequent named score moves. It does not imply general history independence (which fails with new shocks) or the original Dirichlet growth bound.

## Archived transfers

- [June additive-energy majorization correction](https://github.com/eliottcassidy2000/math/commit/ea823624f81f16d6fdbcbe34322ac7d7783c3d83): a single quadratic test does not establish convex order. Check all stop-loss thresholds instead.
- [July c-ruler retirement recursion](https://github.com/eliottcassidy2000/math/commit/86cf614ba865c4b928c08c840559bf2f90390fe5): a cumulative clock may remove batching details only after identifying which old state persists. Here the cohort floor transports; the analytic c-average does not.
- [March concentration/aging note](https://github.com/eliottcassidy2000/math/commit/bfb3b4d52955f38093268592f4c5ce115f2bd466): concentration of a normalized statistic alone does not give an exact first transition. Here the remainder b decides an entire one-pair difference at that transition.
- The atlas [prime-ending flow](https://github.com/eliottcassidy2000/abstract-structures/blob/main/concepts/prime-ending-circulation/README.md) separates a conserved total and its routing, and [local edits vs reads](https://github.com/eliottcassidy2000/abstract-structures/blob/main/concepts/local-update-global-read/README.md) separates cost of changing the board from what the final statistic reads. Neither implies an ordered-prime bound for Gilbreath.

### Replay

36,120 batched checkpoint comparisons against the general water-filling step, including all B from 0 to 300 and initial widths 1 through 10.

```js
const sq=a=>a.reduce((s,x)=>s+x*x,0);
const bal=(B,N)=>Array.from({length:N},(_,i)=>Math.floor(B/N)+(i<B%N?1:0));
function predict(B,s0,R){
 const n=2*s0,a=Math.floor(B/n);
 if(R>=Math.max(0,a-s0))return bal(B,n+2*R);
 return bal(B,n).map(z=>z-R).concat(Array(2*R).fill(s0));
}
function step(z,B,s){
 const f=x=>z.map(d=>Math.min(d+s,Math.max(d-s,x))).concat(Array(2*s).fill(x));
 let lo=-B-1,hi=B+1;
 while(hi-lo>1){const m=(hi+lo)>>1;if(f(m).reduce((a,b)=>a+b,0)<=B)lo=m;else hi=m;}
 const x=f(lo),y=f(lo+1);let t=B-x.reduce((a,b)=>a+b,0);
 for(let i=0;i<x.length&&t;i++)if(y[i]>x[i]){x[i]++;t--;}
 if(t!==0)throw Error("step");
 return x;
}
function canon(a){return a.slice().sort((x,y)=>x-y).join();}
let n=0;
for(let s=1;s<=10;s++)for(let B=0;B<=300;B++){
 let x=bal(B,2*s);let R=0;
 for(const a of [1,1,1,1,1,2,3,5,8,13,21,34]){
   x=step(x,B,a);R+=a;
   if(canon(x)!==canon(predict(B,s,R)))throw Error([s,B,R,x,predict(B,s,R)]);
   n++;
 }
}
const ex=Array.from({length:5},(_,i)=>sq(predict(9,1,i)));
if(ex.join()!=="41,27,17,11,9")throw Error("fixture");
return [n,ex];
```
