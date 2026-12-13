# The double-unread prime collars are negatively coupled in CRT

The [exact double-miss criterion and third occurrence](https://github.com/eliottcassidy2000/math/commit/8888a8105f00db55ff9dfc477ec2808193a7d5ce) require an eleven-prime center pattern B={−30,−28,−24,−18,−16,−10,−6,−4,0,6,12}, and additionally that p−36 and p−34 be composite. The two collar conditions are **not independent**, even in the finite uniform CRT model. This note determines their local coupling; it does not estimate frequencies of actual prime tuples.

## Exact wheel at 30,030

The surviving residues modulo 11 are {1,3,9}, and modulo 13 are {8,9,12}. The older modulo-210 residue is 47. Thus exactly nine residues modulo 30,030 survive B. Among them:
- both collars are forced composite by small divisors in exactly one class, 47 (for centers large enough that divisibility implies compositeness);
- exactly one collar is forced in six classes;
- neither is forced in two classes.

For example, 27,347, the class of the third center, forces the p−34 collar, but not p−36. The explicit large factors of the latter are therefore genuine extra information beyond this wheel.

## Exact coupling and a certified numerical factor

For a prime ℓ let d_ℓ be the number of surviving center residues for B. Choose uniformly from the allowed residues modulo a squarefree wheel W. Conditional on B's wheel survival, different prime coordinates are independent by CRT. At any prime where both collars can be killed, their killing residues are distinct: the two offsets differ by two, and at ℓ=2 neither adds a new obstruction. If only one or neither adds a forbidden residue, joint survival factors locally. If both do, the local ratio of their joint survival probability to the product of their marginal probabilities is
```
((dℓ−2)/dℓ) / ((dℓ−1)/dℓ)^2 = 1 − 1/(dℓ−1)^2.
```
The complete ratio is the product over the latter primes. In particular the ℓ=11 coordinate alone contributes 3/4. Complementing both events preserves the sign of covariance, so the two wheel-compositeness events are negatively correlated as well. The sign and the formula are exact for the uniform CRT model.

In the limit over increasing prime wheels the ratio lies in **[0.72297769, 0.72298494]**. The code below bounds the partial product from both sides using fixed-point floor and ceiling, then brackets the omitted factors using dℓ=ℓ−11 for ℓ>48 and Σ_{n>P}(n−12)^−2≤1/(P−12). This number also equals the exact ratio of singular series S(B∪{−36,−34})S(B)/(S(B∪{−36})S(B∪{−34})), since the standard local normalizing powers cancel. That identity is algebraic, not an assertion that a prime-tuple asymptotic holds.

```js
const B=[-30,-28,-24,-18,-16,-10,-6,-4,0,6,12], P=100003;
const prime=new Uint8Array(P+1).fill(1);prime[0]=prime[1]=0;
for(let t=2;t*t<=P;t++)if(prime[t])for(let j=t*t;j<=P;j+=t)prime[j]=0;
let S=10n**16n,L=S,U=S;
for(let p=2;p<=P;p++)if(prime[p]){
 const banned=new Set(B.map(x=>(-x%p+p)%p));
 if(banned.has(36%p)||banned.has(34%p))continue;
 const d=BigInt(p-banned.size),n=d*(d-2n),D=(d-1n)**2n;
 L=L*n/D;U=(U*n+D-1n)/D;
}
L=L*BigInt(P-13)/BigInt(P-12);
if(L<7229776900000000n||U>7229849400000000n)throw Error([L,U]);
const residues=[];
for(let p=47;p<30030;p+=210){
 if(!B.every(b=>[11,13].every(q=>(p+b)%q)))continue;
 const C=[36,34].map(c=>+([11,13].some(q=>(p-c)%q===0)));
 residues.push([p,...C]);
}
if(JSON.stringify(residues)!==JSON.stringify([[47,1,1],[4247,0,1],[5927,0,0],
 [6977,1,0],[8237,0,1],[15167,0,0],[25037,0,1],[27347,0,1],[27767,1,0]]))
 throw Error("residue table");
```
