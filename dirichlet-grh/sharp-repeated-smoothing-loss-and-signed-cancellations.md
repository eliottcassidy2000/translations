# Sharp repeated-smoothing loss for signed tournament scores

**Bridge:** [riemann-hypotheses](https://github.com/eliottcassidy2000/each-problem/tree/main/riemann-hypotheses) ↔ marked tournament score histories. This extends [the Paley/permutation time inverse](./score-to-permutation-time-inverse-and-smoothing-loss.md) to every fixed smoothing order and gives an exact distinction between signed contrasts and positive masses. It is an obstruction in a signal model, not an estimate on primes.

For integer r≥1, write
```
S_r f(X)=r X^(−r) ∫_0^X (X−t)^(r−1) f(t) dt.
```
The kernel is nonnegative of total mass 1. For r=1 this is the existing time average. Fix 0≤β<1 and let f be 1-Lipschitz. Knowing S_r f(X)=O(X^β) gives the following sharp bounds:
```
signed f:       f(X)=O(X^((r+β)/(r+1)));
nonnegative f:  f(X)=O(X^((1+β)/2)).
```
At the Dirichlet GRH scale β=1/2 the signed worst-case exponents are 3/4, 5/6, 7/8, …; without sign cancellation the first exponent does not get worse with repeated smoothing.

## Inversion bounds

Let F_r be the r-fold primitive of f anchored at 0, so F_r(X)=X^r S_r f(X)/r!. The rth forward difference at stride h, divided by h^r, equals the average of f(X+t_1+⋯+t_r) over [0,h]^r. It differs from f(X) by at most rh. The absolute bound on F_r is O(X^(r+β)); taking h=X^((r+β)/(r+1)) gives the upper bound. For nonnegative f look at S_r f(2X), whose kernel on [0,X] is at least r 2^(−r)/X. Hence ∫_0^X f(t)dt=O(X^(1+β)), reducing to r=1.

## Matching examples with their tails canceled

The nonnegative sharp example uses disjoint triangular pulses centered at geometric scales N_j, of height and half-width N_j^((1+β)/2) and slopes ±1. The accumulated areas through X are O(X^(1+β)), controlling every S_r; the heights saturate the exponent.

For signed sharpness set α=(r+β)/(r+1), A_j=N_j^α. Replace the jth pulse by r+1 disjoint translates of the triangular bump of height A_j and half-width A_j, starting at N_j with spacing 3A_j. Weight its translates by 2^(−r)(−1)^i binom(r,i), 0≤i≤r. Slopes stay at most 1 and there is a peak of magnitude 2^(−r)A_j. All moments of orders below r vanish because an rth finite difference annihilates each such polynomial. Accordingly this group contributes nothing to F_r after its support ends. While inside it, the magnitude of F_r is O_r(A_j^(r+1))=O(N_j^(r+β)), by integrating its bounded amplitude on a group of width O_r(A_j). Take geometric N_j starting sufficiently large to keep groups disjoint; the bound and the peaks follow. Moment cancellation is essential for this construction when r>1.

## The sharp signed example can be a discrete arrival contrast

Normalize its start so f(0)=0. On integer n let A_n=floor((n+f(n))/2), and let B_n=n−A_n. Since f is 1-Lipschitz, A_n advances by 0 or 1, and B_n advances by the complementary amount: there is exactly one arrival per integer. Their contrast A_n−B_n differs from f(n) by less than two; its constant extension between integers differs from f(t) by at most three. The normalized kernels preserve that O(1) error. Thus the obstruction survives positivity of the two **raw** streams and a fixed total arrival count; it is their centered contrast that is signed. This synthetic stream is not supported on primes. Arithmetic using the Euler product may recover sharp equivalences that uniform finite-difference bounds cannot.

For the translation dictionary, full exact histories remain invertible by differentiation. A pointwise exponent bound is a different observer: one may not transport it at the same exponent just because the exact data map is invertible.

## Exact finite moment replay
Test 528 discrete moment cancellations/noncancellations for the same signed translated pulse weights (the continuous proof above uses polynomial cancellation directly):
```js
function choose(n,k){let a=1n;for(let j=1;j<=k;j++)a=a*BigInt(n-j+1)/BigInt(j);return a;}
let checks=0;
for(let r=1;r<=8;r++)for(let A=1;A<=12;A++){
 for(let k=0;k<=r;k++){
  let z=0n;
  for(let j=0;j<=r;j++)for(let u=-A;u<=A;u++){
   const x=BigInt(100*A+3*A*j+u), v=BigInt(A-Math.abs(u));
   z+=(j%2?-1n:1n)*choose(r,j)*v*x**BigInt(k);
  }
  if((z===0n)!==(k<r))throw Error('moment');
  checks++;
 }
}
console.log({checks});
```
