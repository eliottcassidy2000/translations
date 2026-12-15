# A fixed source base changes the exact slack ambiguity threshold

The [packet-by-packet arithmetic replay](https://github.com/eliottcassidy2000/math/blob/86dde704d1faca87917d957c459d733139f93d65/research/project11-slack-decoding-by-distinct-lattice-rays.md) allows an arbitrary canonical denominator. If the source chart supplies the base p and Q is required to be p^e, the same corrupted report can remain unique much longer. This is an additional source hypothesis, not inferred from the packets.

Take the [original packet bank](https://github.com/eliottcassidy2000/absolute-shtuka/blob/52b6d0981068f1dce4953852552ecbca998a0f87/sources/project11-slack-error-locator-floor-sum-decoder.md), with m=17 and base p=3. Keep the usable moduli 25,49,11,17,19 and allow at most one bad packet of modulus at most 49. The recovered coordinate **14/243 is unique through exponent 12,244**, after which the first different coordinate has canonical denominator **3^12245** and remainder 5. Exponents 5 and 6 with remainders 5 and 15 encode the *same* coordinate. With the 19 packet deleted the first different coordinate is at exponent 1365; with both 11 and 19 deleted it is at exponent 277.

## Orbit certificate

For each possible discarded packet, let G be the product of retained moduli and let r be the CRT report (the full report may just be reduced modulo G). All retained packets agree exactly when d ≡ (1−mr)p^e mod mG, because the numerator is (p^e−d)/m and the denominator is a unit at these packets. The residue automatically forces integrality of the numerator. Since d lies in [0,m−1], each exponent gives either one solution or none. Test one cycle of that residue. When p is a unit modulo mG, its period divides ord_{mG}(p); more precisely, one can use ord_{mG/gcd(1−mr,mG)}(p). When checking a finite exponent cutoff it is also possible simply to test each exponent up to floor(log_p X). This costs logarithmically many tests in X per allowed packet drop, not X denominator trials. Testing exactly one drop suffices to include the no-error case as well.

For the full bank, drops 25,11,17,19 respectively give periods 85680,85680,5040,28560 for p mod mG, with no valid remainders in any period. Drop 49 gives period 12240 and precisely (e,d)=(5,5),(6,15) per period. Their first repeat produces a different rational coordinate since 0≤d<m is unchanged and the denominator grows.

```js
const m=17n,r=3066473n,p=3n;
const mod=(a,L)=>(a%L+L)%L;
function bank(M){
 const N=M.reduce((a,b)=>a*b,1n);
 let first=Infinity;
 for(const q of M){
  const L=m*N/q;
  let v=1n,e=0, hits=[];
  do {
   e++;v=p*v%L;
   const d=mod((1n-m*r)*v,L);
   if(d<m)hits.push([e,d]);
  }while(v!==1n);
  for(const [a,d] of hits){
   const same=(a===5&&d===5n)||(a===6&&d===15n);
   first=Math.min(first,same?a+e:a);
  }
 }
 return first;
}
const out=[bank([25n,49n,11n,17n,19n]),bank([25n,49n,11n,17n]),
           bank([25n,49n,17n])];
if(String(out)!=="12245,1365,277") throw Error(String(out));
```

This exact threshold uses the given fixed base. It is not an original Lean exponent cutoff, does not recover raw slots, and says nothing about ambiguity if the source base itself is allowed to vary.
