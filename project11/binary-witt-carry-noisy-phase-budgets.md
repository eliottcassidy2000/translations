# Literal binary Witt carry: known phase changes noisy read budgets

**Scope:** the first carry in W₂(F₂)=ℤ/4 with arbitrary XORs of the low input digits, and at most one wrong returned bit. The high input digits, plus the low total in the marked rows below, are supplied without error. These are finite query costs, not a new step of the released mixed-characteristic arithmetic.

The [original local carry translation](https://github.com/eliottcassidy2000/math/commit/cbd34dc23bd20a563f3f683067844b5ab5b000b8) writes the high digit of a sum of m binary Witt words, after dropping the known sum of high digits, as q=Σ_(i<j)x_i x_j. The polar form is (Σu_i)(Σv_i)+u·v. Thus without the low total the rank is m for m even and m−1 for m odd, with a changing radical for m≡3 mod 4. If the low total b is supplied, the rank is m−1 for odd m and m−2 for even m. At even m the radical changes the carry iff b+m/2 is odd. The [adaptive noisy leaf bound](https://github.com/eliottcassidy2000/math/blob/fcd712973ac9f7d0f289eb26b3cf5969571634a9/research/quadratic_apex_adaptive_lies_leaf_capacity_and_balanced_syndromes_20261215.md) transfers with the actual rank of this phase, not the unrestricted coordinate count.

For four summands, the exact arbitrary-XOR budgets with one wrong reply are:

| Supplied low total | Reduced quadratic (up to linear changes/complement) | Adaptive reads | Fixed reads |
|---|---|---:|---:|
| even | uv, plus an invisible coordinate | 4 | 5 |
| odd | uv+w | 5 | 6 |
| none | uv+wz | 6 | 7 |

Fixed budgets are the shortest binary linear codes of distance three on the relevant coordinates, by the [direction criterion](https://github.com/eliottcassidy2000/math/commit/e93cf4a3403dfbfcf08fed84921ff1d4b56bbfe0). The listed lengths follow from the radius-one sphere bound and are realized by using distinct nonzero syndrome columns. In adaptive trees the state has a zero-disagreement set and a one-disagreement set. A requested answer intersects both sets with its primitive halfspace and moves the opposite half of the zero-disagreement set into the one-disagreement set. Only the union's carrying value matters, not the recovery of every bit. The recurrence below tries every XOR at every step and terminates only when that union is monochromatic. Repeats are allowed and separately faultable.

No result here is about third or later Witt digits, interval-constrained measurements, or an unrestricted arithmetic lifting class. The lower phase can be an expensive faultable observation in its own right; it is not subsidized by this table.

## Finite replay
```js
function replay(){
const par=x=>{let p=0;while(x){p^=1;x&=x-1;}return p;};
function solve(n,F){
 const N=1<<n,M=N===32?-1:(1<<N)-1, Y=Array.from({length:N-1},(_,i)=>{let a=0;for(let x=0;x<N;x++)if(par(x&(i+1)))a|=1<<x;return a;}); 
 let ones=0;for(let x=0;x<N;x++)if(F(x))ones|=1<<x;
 let out=[];
 for(let k=0;k<=8;k++){
  const memo=new Map();
  const can=(S,T,d)=>{
   let U=S|T;if(!(U&ones)||!(U&~ones))return true;
   if(!d)return false;
   let key=[S,T,d].join(",");if(memo.has(key))return memo.get(key);
   for(const a of Y){
    if(can(S&a,(T&a)|(S&~a),d-1)&&can(S&~a,(T&~a)|(S&a),d-1)){memo.set(key,true);return true;}
   }
   memo.set(key,false);return false;
  };
  let ok=can(M,0,k);out.push([k,ok,memo.size]);if(ok)break;
 }
 return out;
}
return {quiet:solve(2,x=>(x&1)&&(x&2)),active:solve(3,x=>+(!!((x&1)&&(x&2)))^((x>>2)&1)),full4:solve(4,x=>(Math.floor(x.toString(2).replace(/0/g,"").length/2)&1))};
}
console.log(replay());
```
