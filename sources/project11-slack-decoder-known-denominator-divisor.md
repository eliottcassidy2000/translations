# A known denominator divisor buys CRT precision in Project 11 slack recovery

The [one-sided floor-sum decoder](https://github.com/eliottcassidy2000/absolute-shtuka/blob/52b6d0981068f1dce4953852552ecbca998a0f87/sources/project11-slack-error-locator-floor-sum-decoder.md) bounds the rectangle using the full source denominator Q. The [marked-lattice register](https://github.com/eliottcassidy2000/abstract-structures/blob/main/concepts/marked-integral-lattice/README.md) suggests first removing any forced divisor from the denominator coordinate, without removing it from the reconstruction formula.

**Claim.** Keep the packet model of that decoder. Suppose additionally that a positive integer D is known to divide the canonical denominator Q. With Q ≤ X, set K = B floor(X/D) and Y = B(m−1). Recovery is certified by KY < mM. For a known source base p and a guaranteed lower exponent e0, use D = p^e0. Do not infer the lower exponent from a possibly corrupt packet. The condition is sufficient, not necessary.

**Proof.** Write Q = DQ0 and d = Q−mc. Put L = mM and a = D(1−mr) modulo L. If b is the product of effective bad packet moduli, then (q,z)=(bQ0,bd) satisfies z ≡ aq modulo L, because D(1−mr)Q0−d=m(c−rQ). It lies in 1 ≤ q ≤ K, 0 ≤ z ≤ Y. The determinant of any two rectangle points is divisible by L and at most KY in absolute value. Therefore all its lattice points are collinear with the true one. Two floor sums and binary search find the first point, and the recovered coordinate is (Dq−z)/(mDq). There is no new modular division by D, including at primes dividing m. The usual unit-at-packets premise for Q still applies.

**Replay.** With D=9, remove the mod-19 packet from the original example, retain the corrupted mod-49 packet and the loss of one digit at 17. The raw height bound is 11,524,800, exceeding the determinant modulus 3,894,275. The normalized bound is 1,267,728, and the first point (1323,245) recovers 14/243.

```js
function inv(a,m){
 let [r,s,u,v]=[a,m,1n,0n];
 while(s){const q=r/s;[r,s]=[s,r-q*s];[u,v]=[v,u-q*v];}
 if(r!==1n)throw Error("not a unit");return (u%m+m)%m;
}
const mod=(a,m)=>(a%m+m)%m;
function floorSum(n,m,a,b){
 let ans=0n;
 while(true){
   if(a>=m){ans+=(n*(n-1n)/2n)*(a/m);a%=m;}
   if(b>=m){ans+=n*(b/m);b%=m;}
   const y=a*n+b;
   if(y<m)return ans;
   [n,b,a,m]=[y/m,y%m,m,a];
 }
}

const m=17n,Q=243n,d=5n,X=300n,B=49n,D=9n;
let r=0n,M=1n;
for(const [p,n,error] of [[5n,2n,0n],[7n,2n,9n],[11n,1n,0n],[17n,2n,0n]]){
 let s=0n,ms=m;while(ms%p===0n){ms/=p;s++;}
 const R=p**(n-s),raw=mod(d*inv(Q,p**n)+error,p**n);
 if((1n-raw)%p**s)throw Error("unusable packet");
 const v=mod((1n-raw)/p**s*inv(ms%R,R),R);
 r+=M*mod((v-r)*inv(M%R,R),R);M*=R;
}
const L=m*M,K=B*(X/D),Y=B*(m-1n),a=mod(D*(1n-m*r),L);
if(K*Y>=L || B*B*X*(m-1n)<L)throw Error("wrong comparison");
function count(N){return N+floorSum(N,L,a,a)-floorSum(N,L,a,a+L-1n-Y);}
if(!count(K))throw Error("empty rectangle");
let lo=1n,hi=K;
while(lo<hi){const q=(lo+hi)/2n;if(count(q))hi=q;else lo=q+1n;}
const z=mod(a*lo,L);
if(z>Y || lo!==1323n || z!==245n || (D*lo-z)*Q!==m*D*lo*14n)throw Error("wrong recovery");
```

This is a conditional normalized-coordinate recovery improvement. It does not establish the original Lean prime-window or denominator cutoff, nor construct an absolute shtuka.
