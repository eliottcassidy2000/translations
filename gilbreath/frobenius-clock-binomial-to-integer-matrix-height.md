# Local clock digit to real integer matrix height

Use the natural cyclic shift permutation matrix as T. The algebra map identifies stencil multiplication with ordinary matrix composition. To retain the lift modulo 2^r, represent each coefficient by an integer in its residue class. On an odd clock wider than L=2^(r−1) the folded binomial has distinct addresses, so centering each residue finds the least absolute row sum and the least maximal coefficient simultaneously. The inverse reads every coefficient from a single marked row. The real comparison fails to transfer if rational weights, a different basis or normalization are introduced.

Replay of the nontrivial sums used in Slack:
```js
for(let r=2;r<=13;r++){
 const L=2**(r-1),M=2*L; let B=1n, norm=0, max=0;
 for(let j=0;j<=L;j++){
  if(j) B=B*BigInt(L-j+1)/BigInt(j);
  const a=Number(B%BigInt(M)), b=Math.min(a,M-a);
  norm+=b; max=Math.max(max,b);
 }
 if(max!==L || 3*norm<2*L*L+4 || 6*norm>5*L*L-6*L+16)
  throw Error("height");
 if(r===13&&norm!==12597936) throw Error("check");
 console.log(r,L,norm);
}
```
[Proof](https://github.com/eliottcassidy2000/math/blob/7e798a53e9c2aa94810459974b47041667ee7ffd/research/heraclitus_rule90_frobenius_lift_archimedean_integer_height_20261214.md).
