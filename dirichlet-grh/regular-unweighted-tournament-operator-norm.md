# Dirichlet GRH as an operator-norm cutoff in regular unweighted tournaments

**Status: exact equivalence, not a proof of GRH.** This is a second representation alongside the [weighted triangle-circulation translation](triangle-circulation.md). It uses no real arc weights, includes the principal mode in the same reading, and needs only O_q(sqrt(x) log³(2x)) vertices at arithmetic height x. The marked operator is a rectangular compression, not the ordinary spectrum of the whole tournament.

## A finite marked compression with an exact inverse

Let G=(Z/qZ)^×, with size g. Suppose e:G→Z takes values in [−M,M], where M is a positive integer. Set L=2M. Start with two shores, each having a cell of L base sites for each group element. Between left cell u and right cell v, orient base arc (i,j) left-to-right when j−i modulo L is below M+e(uv⁻¹); otherwise orient it right-to-left. The L-by-L sign matrix has every row sum 2e(uv⁻¹). Orient comparisons within a shore arbitrarily.

Turn this base tournament into a regular odd tournament as follows. Replace each base site by a plus and minus port, with plus beating minus. If base arc a→b holds, replace the comparisons between its ports by the directed four-cycle a⁺→b⁺→a⁻→b⁻→a⁺. Add an apex that beats each plus port and loses to each minus port. Each port has exactly one win in every other pair, and exactly one among its partner and the apex. The apex wins once per pair. This gives a genuine regular tournament on 4gL+1=8gM+1 vertices.

Mark on each shore and in each cell the sum of the signs (+ at plus ports, − at minus ports), normalized by sqrt(2L). These are orthonormal cell vectors. The left-to-right compression C of the skew sign matrix in these bases satisfies
```
C_(u,v) = 4 e(uv⁻¹).
```
Indeed each base sign contributes four times itself to the unnormalized contrast pairing, divided by 2L, and a cross block has all its L row sums equal to 2e. Thus e is recovered from one marked column without ambiguity. The character vectors diagonalize this group convolution, giving
```
‖C‖_(2→2)/4 = max_chi |Σ_(a in G) e(a) chi(a)|.
```
Complex conjugating the character labels changes nothing about the maximum. The trivial character is included: there is no need for a separate principal-mode measurement.

## Deterministic cap, and where all the analytic work remains

For x≥2, put
```
E_a(x) = Σ_(n≤x, n≡a mod q) Λ(n) − x/g,
M(x) = ceil(sqrt(x) [log(2x)]³),
e(a) = clip_[−M,M](round(E_a(x))).
```
For a fixed modulus q, the assertion is:

> For all sufficiently large x, the marked compression of the tournament above satisfies ‖Cₓ‖ < 4M(x).

The assertion for all moduli q≥2 is equivalent to Dirichlet GRH. The forward use of GRH is the [Dirichlet explicit-formula bound](https://arxiv.org/abs/2301.13457): character sums of Λ, with x subtracted for the principal character, are O_q(sqrt(x) log²(2x)). This makes each E_a below the cap eventually by finite Fourier inversion; rounding changes any character coefficient by ≤g/2. Hence the marked strict cutoff holds eventually.

Conversely, since a matrix norm dominates each entry, the strict cutoff guarantees every capped entry has magnitude < M, so **no clipping has occurred**. In particular each E_a has magnitude O(sqrt(x) log³(2x)), allowing a rounding error of at most 1/2. Fourier transforming gives this bound for all character sums after subtracting their proper main terms. For Re s>1, partial summation identifies the integral of the discrepancy against s x^(−s−1) with −L'(s,chi)/L(s,chi) minus its principal-pole term. The discrepancy bound continues the integral holomorphically to Re s>1/2. A zero of L there would give a pole, so none exists. The functional equation for primitive characters reflects the nontrivial zeros; finite Euler factors from imprimitive characters introduce no new zeros in that open half-plane. This is Dirichlet GRH, including ζ via the principal character. This is not an equivalence for arbitrary motivic L-functions or all Dedekind zeta functions.

**Inverse and information loss.** At a fixed x the marked compression recovers the capped integers exactly, not the discarded residual precision or how far an overflow exceeded the cap. Overflow itself cannot hide from the strict cutoff. With a larger cap and finer scaling one may retain any desired rounding precision, but that is not necessary for this equivalence. The arithmetic height x, residue labels and two contrast subspaces are essential parts of the translation. No claim is made that the unmarked tournament spectrum reconstructs them. The original proof burden is proving the marked upper cutoff eventually; obtaining a regular completion merely makes the geometry of the information explicit.

## Square-height sampling is enough

The same equivalence requires testing only x=j² for all sufficiently large integers j. The forward direction is unchanged. Conversely the square-height cutoff bounds each unrounded class error at both j² and (j+1)². The uncentered class counts are monotone, so at any intermediate x the two endpoint estimates sandwich it with an additional error at most (2j+1)/g on either side. This is O_q(sqrt(x)), smaller than the allowed cap bound; the Mellin argument then applies unchanged. Thus on this discrete test sequence the host size is O_q(j log³(2j)), with no need to build a board at every integer height. This is an all-eventually-square test, not a claim that an arbitrary sparse subsequence is enough.

## Exact finite checks

For a cyclic group use additive residue labels in the following replay. It verifies full regularity and the compression factor without floating point beyond exact small integer division.
```js
function check(g,e,M){
 const L=2*M,K=g*L,n=4*K+1,A=Array.from({length:n},()=>new Int8Array(n)),ap=n-1;
 function arrow(x,y){A[x][y]=1;A[y][x]=-1;}
 const col=(shore,h,i)=>((shore*g+h)*L+i);
 for(let x=0;x<2*K;x++){arrow(2*x,2*x+1);arrow(ap,2*x);arrow(2*x+1,ap);}
 for(let x=0;x<2*K;x++)for(let y=x+1;y<2*K;y++){
  let t=true;
  if(x<K&&y>=K){const r=Math.floor(x/L),s=Math.floor((y-K)/L),i=x%L,j=(y-K)%L;
   t=(j-i+L)%L<M+e[(r-s+g)%g];}
  const a=t?x:y,b=t?y:x;
  arrow(2*a,2*b);arrow(2*b,2*a+1);arrow(2*a+1,2*b+1);arrow(2*b+1,2*a);
 }
 if(A.some(a=>a.reduce((s,t)=>s+t,0)!==0))throw Error("nonregular");
 const C=Array.from({length:g},(_,r)=>Array.from({length:g},(_,s)=>{
  let e=0;for(let i=0;i<L;i++)for(let j=0;j<L;j++){const a=2*col(0,r,i),b=2*col(1,s,j);e+=A[a][b]-A[a+1][b]-A[a][b+1]+A[a+1][b+1];}return e/(2*L);
 }));
 if(C.some((a,i)=>a.some((t,j)=>t!==4*e[(i-j+g)%g])))throw Error("compression");
 return {n,C};
}
console.log(check(4,[-3,1,2,0],3),check(2,[2,-2],2));
```
