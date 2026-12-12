# Dirichlet GRH via a marked permutation-tournament bank

**Each-problem folders:** [riemann-hypotheses](https://github.com/eliottcassidy2000/each-problem/blob/386be57e2582daac3adf22f4af0e19b1c14840bb/riemann-hypotheses/README.md) ↔ [tournament-palette-banks](https://github.com/eliottcassidy2000/each-problem/blob/8d74c21a0a3b2aa699c9ead6c6c492c05fa89012/tournament-palette-banks/robust-cycle-reads.md). Exact translation of fixed-modulus Dirichlet GRH (including the separate principal mode), not all motivic GRH. This companion to [the signed triangle energy](./triangle-circulation.md) keeps the full centered vector, gives a spectral operator-norm test, and records the gauge used in cycle reads.

## Two marked shores with a group law

Fix a modulus q. Let G=(Z/qZ)^× with g elements and identity 1. For a∈G, put a tournament on two marked copies L_x,R_y of G. Across the shores put L_x→R_y exactly when y=xa; otherwise put R_y→L_x. Orient within either shore arbitrarily. The cross-sign matrix is B_a=2P_a−J, where P_a f(x)=f(xa) and J is the all-ones matrix. Thus each term of the bank is a genuine unweighted tournament; the sum of terms below is a weighted, marked observer, not the adjacency of one unweighted tournament.

For a real residue-mass vector v=(v_a), let V=Σv_a, let H=I−J/g, and define
```
C(v) = (1/2) H (Σ_a v_a B_a) H
     = Σ_a v_a P_a − (V/g) J.
```
Its row indexed by 1 is exactly (v_y−V/g). This is the inverse up to the one scalar V. The multiplication marks matter: arbitrary independent relabelings of the shores need not preserve that inverse. Equivalently the real skew block form [0,C;−Cᵀ,0] has nonconstant singular values observed by its skew spectrum, but the spectrum alone forgets the characters' names and phases.

A normalized group character χ is an eigenvector of C(v) with eigenvalue Σ_a v_a χ(a) if χ is nontrivial, and 0 otherwise. Therefore
```
||C(v)||_op = max_(χ nontrivial) |Σ_a v_a χ(a)|;
||C(v)||_F² = g Σ_a |v_a−V/g|².
```
This is one operator norm rather than the triangle trace; the two are equivalent at fixed g with the usual √g factor, not identically equal. The latter equation is the exact connection to the preexisting triangle energy.

## Analytic equivalence and its surviving burden

Take v_a(X)=Σ_(p≤X,p≡a mod q) (1−p/X) log p, as in the triangle entry. The test for all Dirichlet L-functions at this fixed modulus is
```
||C(v(X))||_op + |V(X)−X/2| = O_(q,ε)(X^(1/2+ε)) for all ε>0.
```
Under Dirichlet GRH this follows from the [standard conditional prime-power estimate](https://doi.org/10.1093/qmath/haad031), then averaging it to this smoothed sum, and omitting proper prime powers with cost O(√X log²X). Conversely reinsert those powers, take each Fourier component, and integrate against X^(−s−1): the integral of a von Mangoldt sum smoothed by 1−n/X is −L′(s,χ)/(s(s+1)L(s,χ)) for Re(s)>1. The bound analytically continues the error integral to Re(s)>1/2 after subtracting the principal pole term, so there are no zeros to the right; the functional equation across primitive conjugate characters rules out the other half. Removing finitely many Euler factors at primes dividing q causes no zeros there. The scalar is necessary to carry the zeta mode in this projection. No bound uniform in q is inferred.

## Translation to a cycle palette with an inverse

For a marked triangle read, use the real additive palette and vertices G plus apex o. Put value zero on all apex edges, and value v_b−v_a on the ordered pair a→b (with antisymmetric extension regardless of its tournament orientation). The oriented circulation on o→a→b→o is exactly v_b−v_a. Along a spanning tree, integration of the measured differences recovers the row of C(v) by imposing mean zero. Thus on this specified arithmetic subspace the rooted cycle bank and centered spectral block are reversible before forgetting labels. For general palette assignments this is only a subspace: the block does not recover arbitrary skew arc labels or replace the robust adversarial-error problem. Conversely a robust finite palette bank supplies no bound on the arithmetic size of the measured contrasts as X grows.

**Next test:** bound the operator norm of the actual sequence of residue-weighted tournament blocks (or its character modes), not the size of each separate ±1 matrix. The finite dictionary gives the correct amplification and inverse; it does not prove square-root cancellation.

## Exact finite replay
```js
const gcd=(a,b)=>b?gcd(b,a%b):a;
let masks=0,tests=0;
for(let q=2;q<=64;q++){
 const G=Array.from({length:q-1},(_,i)=>i+1).filter(x=>gcd(x,q)===1),g=G.length;
 const map=new Map(G.map((a,i)=>[a,i]));
 for(let t=0;t<3;t++){
  const a=G.map((x,i)=>(x*x+3*t*x+i)%23),A=a.reduce((x,y)=>x+y,0);
  const target=G.map(x=>G.map((_,j)=>{
   const e=G.findIndex(z=>x*z%q===G[j]);return g*a[e]-A;
  }));
  const B=G.map(x=>G.map(y=>G.reduce((s,z,i)=>s+(x*z%q===y?1:-1)*a[i],0)));
  if(map.get(1)!==0)throw Error('identity');
  let F=0;
  for(let i=0;i<g;i++)for(let j=0;j<g;j++){
   const doubled=g*B[i][j]-(2-g)*A;
   if(doubled!==2*target[i][j])throw Error('centered cross block');
   F+=target[i][j]**2;masks++;
  }
  if(F!==g*a.reduce((s,x)=>s+(g*x-A)**2,0))throw Error('energy');
  if(target[0].some((v,i)=>v!==g*a[i]-A))throw Error('inverse');
  tests++;
 }
}
console.log({tests,masks});
```
