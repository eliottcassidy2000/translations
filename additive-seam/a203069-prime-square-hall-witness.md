# A203069: a prime square changes 36 optimal seam repairs

[The full layout census](https://github.com/eliottcassidy2000/math/blob/9b19da1f010c2fd28eb91438d68af292a20e9683/research/a203069_full_optimal_seam_layout_displacement_spectrum.md) compares the first 64 labels in their order of occurrence, using either A203069 or composites detected by 3,5,7. The orders differ by exactly one transposition, 61↔63, with 62 between. The first branching sum is 60+61=11². The wheel rejects that square and instead takes 60+63=123=3·41. The reflected pair of routes reunites after projection to these 64 labels. The transposition is XOR 2 on their zero-based labels 60 and 62, so kernels containing 2 cannot see it.

The aggregate differences hide cancellations. Retaining the identity of the kernels, the exact changes (wheel → actual) are:

- 16 kernels go 21→22, and 8 go 22→21.
- 8 kernels go 37→38, and 4 go 38→37.
- No other kernel changes. Thus 36 kernels change, not 12. The best repair remains six.

Every failure in these changes has the same Hall witness: three cosets require the same two consecutive slots. For distance 21 the slots are 5 and 6 (zero-based); at 37 they are 3 and 4. This is the same spacing rule displaced by two blocks: 37−21=2·8. No individual interval is empty. The transposition creates or removes a collective obstruction, not an individually impossible placement.

In the layout test let [a,b] be the extrema of a coset. The interval of permissible slots at distance d is [ceil((b−7−d)/8), floor((a+d)/8)] clipped to [0,7]. Interval Hall witnesses can be tested by counting the intervals contained in each consecutive slot range. Indeed an arbitrary set of slots has disjoint consecutive components, and a nonempty contained interval lies entirely in one component.

## Replay

Append this to the previous census's JavaScript, reusing order and kernels:

```js
function layout(P,K,d) {
  const seen=new Set(), I=[];
  for(const x of P) if(!seen.has(x)) {
    const S=K.map(k=>k^x);
    S.forEach(y=>seen.add(y));
    const Q=S.map(y=>P.indexOf(y));
    I.push([Math.max(0,Math.ceil((Math.max(...Q)-7-d)/8)),
            Math.min(7,Math.floor((Math.min(...Q)+d)/8))]);
  }
  const bad=I.filter(([a,b])=>a>b).map(()=>["empty"]);
  if(bad.length)return bad;
  for(let l=0;l<8;l++) for(let r=l;r<8;r++) {
    const n=I.filter(([a,b])=>a>=l&&b<=r).length;
    if(n>r-l+1)bad.push([l,r,n]);
  }
  return bad;
}
const P=order(false), Q=order(true), changes={};
for(const K of kernels.values()) {
  const d=R=>Array.from({length:64},(_,i)=>i)
                  .find(i=>!layout(R,K,i).length);
  const a=d(P), b=d(Q);
  if(a===b)continue;
  const key=JSON.stringify([b,a,layout(a>b?P:Q,K,Math.min(a,b))]);
  changes[key]=(changes[key]||0)+1;
}
console.log(changes);
```
