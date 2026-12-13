# Exact local spacings for 3–15 equally spaced A203069 double-miss centers

The [unconstrained cluster packing](https://github.com/eliottcassidy2000/abstract-structures/blob/2188722b2ce4e6154dc7e66b0eeece5998236826/matrix-tournament/a203069-double-miss-cluster-packing.md) gives diameter bounds and settles equally spaced triples and quadruples. Here the exact **local** spacing is computed for every length from 3 to 15. This says when the union of required prime sites is admissible and the composite collars can be forced. It does not claim an actual equally spaced cluster of unread pairs.

For m centers in an arithmetic progression of difference D, at every prime ℓ there must be a length-m progression of step D mod ℓ in the allowed core residues
```
Rℓ = {r mod ℓ : r+b is nonzero mod ℓ for every b in B},
B = {−30,−28,−24,−18,−16,−10,−6,−4,0,6,12}.
```
Only primes at most 11m need testing, since the union has at most 11m offsets. At a prime with no nonzero acceptable step, ℓ must divide D. Let L be the product of those mandatory primes. For every other prime that excludes some steps, test D=L·t against its exact allowed step list. The first surviving positive t certifies the sharp local spacing.

m | Mandatory factor L | First multiplier t | Least spacing D
---:|---:|---:|---:
3 | 30,030 | 5 | 150,150
4 | 30,030 | 5 | 150,150
5 | 30,030 | 102 | 3,063,060
6 | 570,570 | 283 | 161,471,310
7 | 9,699,690 | 18 | 174,594,420
8 | 9,699,690 | 1,656 | 16,062,686,640
9 | 9,699,690 | 1,656 | 16,062,686,640
10 | 9,699,690 | 44,454 | 431,190,019,260
11 | 223,092,870 | 95,729 | 21,356,457,352,230
12 | 223,092,870 | 301,846 | 67,339,690,438,020
13 | 223,092,870 | 661,447 | 147,564,109,582,890
14 | 6,915,878,970 | 609,964 | 4,218,437,200,057,080
15 | 200,560,490,130 | 106,984 | 21,456,763,476,067,920

For the first increase, five centers require spacing 3,063,060, just over twenty times the spacing for four. At six centers divisibility by 19 becomes mandatory, but 17 is not mandatory until seven centers. Thus the local progression tests cannot be replaced by consecutive prime cutoffs.

Each positive result extends to a tuple with all collars forced composite on a single arithmetic progression of starting centers. Choose one surviving starting residue per obstructing prime up to 11m. For each collar choose a fresh prime larger than 11m and larger than every integer offset difference, and make only that collar a fixed multiple of its selected prime. No collar equals a core site, since D is at least 210 and a same-center collar is outside the core. CRT combines these choices into one admissible family of linear forms. A prime-tuple conjecture for that family would realize the spacing infinitely often; the argument here is only local. Conversely a smaller spacing forces a prime divisor of a core site, so it is impossible for actual clusters whose core primes all exceed 11m.

## Replay
```js
const B=[-30,-28,-24,-18,-16,-10,-6,-4,0,6,12],P=[],mod=(x,p)=>(x%p+p)%p;
for(let p=2;p<=352;p++)if(P.every(x=>p%x))P.push(p);
function calc(m,cap=1000000){
 let L=1n,F=[],opts=[];
 for(const p of P.filter(p=>p<=11*m)){
  const R=new Set(Array.from({length:p},(_,r)=>r).filter(r=>B.every(x=>mod(r+x,p))));
  const U=Array.from({length:p},(_,d)=>+[...R].some(r=>{
    for(let i=1;i<m;i++)if(!R.has((r+i*d)%p))return false;return true;
  }));
  if(U.reduce((s,x)=>s+x,0)===1){L*=BigInt(p);F.push(p);}else if(U.some(x=>!x))opts.push([p,U]);
 }
 const T=opts.map(([p,U])=>[p,U,Number(L%BigInt(p))]);
 let t=1;while(t<=cap&&T.some(([p,U,l])=>!U[(l*t)%p]))t++;
 return {m,F,L:String(L),t,D:t<=cap?String(L*BigInt(t)):null};
}
const counts=Array.from({length:13},(_,i)=>calc(i+3));
if(counts.map(x=>x.D).join()!=="150150,150150,3063060,161471310,174594420,16062686640,16062686640,431190019260,21356457352230,67339690438020,147564109582890,4218437200057080,21456763476067920")throw Error("spacing");
console.log(counts);
```
