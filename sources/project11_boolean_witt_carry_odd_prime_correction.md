# The odd-prime Witt carry survives a valid Project 11 evaluation

The [Boolean carry calculation](https://github.com/eliottcassidy2000/absolute-shtuka/blob/3487d3aea98ebc3f03a379912c453063c1cf5231/sources/witt-carry-sharp-multi-input-interaction-order.md) gives a sharp mixed-interaction order. There is one needed correction at odd primes: a Witt coordinate of an integer is **not** its ordinary base-p digit. The sharp interaction and separation ranks nevertheless hold, and a three-slot relation makes the truncation error visible to the actual first-stage scalar.

## Correct Boolean computation

Write f_j(s) for Witt coordinate j of the integer s in W(F_p)=Z_p. In the [Teichmüller expansion](https://www.cambridge.org/core/services/aop-cambridge-core/content/view/2B85E7868F9D44059BA8DAE7ECD8EEE0/S0027763000010692a.pdf/nonarchimedean-geometry-of-witt-vectors.pdf#page=22), the coefficients are lifted by Teichmüller, not represented by least positive residues. For example at p=3 the integer 2 has Witt coordinates (2,1) through depth two: its first lift is −1 mod 9, and 2=−1+3. Thus the degree-p elementary symmetric polynomial alone does not give the first carry on Boolean inputs at odd p.

Still, when d=p^j, the d-fold forward difference of f_j at zero is **1 mod p**. All interior binomial coefficients vanish mod p and f_j(d)−f_j(0)=1. On Boolean inputs the universal Witt addition coordinate has total degree at most d by weighted homogeneity on head slots. Its unique Boolean multilinear polynomial is symmetric, hence a combination of elementary symmetric functions of degrees ≤d, with coefficient 1 in degree d. Lower-degree terms can be present. The highest additive interaction order is therefore exactly d, as before. For a split into two blocks with at least d sites each, the coefficient matrix in the two elementary-symmetric banks has ones on the i+j=d anti-diagonal and zeros above that degree. Each bank is independent (test at 0,…,d ones), so the rank remains d+1, or d−1 after removing the two pure-block terms.

## A named scalar at a valid source point

Take the **same** linear relation ρ=X+Y−Z through all tests. Let s vary from 0 to d−1 and use the exact integer point (X,Y,Z)=(s,1,s+1). Compute the sum of the two input Witt vectors correctly below slot j; in slot j replace it by the coordinatewise sum of the two input j-th coordinates, deleting just the incoming carry. Then subtract the exact Witt vector for Z. The result is zero below slot j; its top coordinate is
```
E(s) = f_j(s) − f_j(s+1)   in F_p .
```
This is because the lower digits of the fictitious sum and Z agree, and f_j(1)=0 for j≥1. On the Boolean family s=sum of d−1 bits, the full mixed difference of E is −Δ^d f_j(0)=−1. The true relation reads zero on the whole family. This evaluates the deleted operation on a family of points in **three** source slots; it does not claim a d−1 arity lower bound on functions of those three compressed slots.

This can be embedded in the [actual rational first-stage interface](https://github.com/1337isnot1337/alpoge-lean-deobfuscated/blob/efefbbd2a8412928ebe6e649964f1e05a4f5bcb9/Integration/Vanishing.lean#L116-L151). Choose n=j+1, k≥max(5,n), a prime p>k, and a fourth slot T, the sole factor, with exponent 2. Set every τ to 1/4 and γ=1/4. Set T to a positive integer T₀≥d prime to p and J=4 log T₀; increase T₀ as needed for J₀. Then the height margin γ+1/k≤1/2 holds, and coefficients have height zero. The top coordinate ρ_j is one of the relation generators: its normalized weight is one, and its τ-weight is 1/4. It lies in the actual first stage with constant multiplier.

In this family the **entire true stage** evaluates to zero: use the [split linear relation projection](https://github.com/eliottcassidy2000/translations/blob/2cb4bd0706b577bedf0a7bc7adff8705ed1abd90/sources/project11_first_stage_split_linear_relations_scalar_lcm.md), eliminating Z with all carries. The projected sole factor has τ-degree 1/2, exceeding the fresh cutoff. In contrast, the modified generator itself passes the polynomial weight cuts, because the deleted carry and remaining terms have the same weight, yet evaluates to E(s). Substituting that generator in place of the true carry-aware one would therefore report false failure at some marked points.

For p=7, j=2, k=5 and s=1, the true relation is 1+1−2=0. The third Witt coordinate of 2 is 3; ignoring that addition carry produces the residue 4. Across the 48-bit parametrization, the alternating difference of the false scalar is −1 mod 7. This is a residue-field read, not a metric height loss. The [residue-tree register](https://github.com/eliottcassidy2000/abstract-structures/blob/main/concepts/residue-tree-precision/README.md) gives the parallel warning about retaining the actual carry mark.

```js
function teich(a,p,w){
 const M=p**BigInt(w);let q=p**BigInt(w-1),x=a%p,y=1n;
 while(q){if(q&1n)y=y*x%M;x=x*x%M;q>>=1n;}return y;
}
function f(a,p,j){
 for(let w=j+1;w>1;w--){
  const M=p**BigInt(w);a=(a-teich(a,p,w)+M)%M/p;
 }
 return a%p;
}
if(f(2n,3n,1)!==1n||f(2n,7n,2)!==3n)throw Error("coordinate");
for(const p of [2n,3n,5n,7n,11n,13n])for(let j=1;j<=3;j++){
 let sum=0n;const d=p**BigInt(j);
 for(let a=0n;a<d;a++)sum+=f(a,p,j)-f(a+1n,p,j);
 if((sum%p+p)%p!==p-1n)throw Error("mixed difference");
}
```

This confirms that a specific valid scalar test needs the carry. It does not imply that every actual lower-cut comparison needs all symbolic carry coefficients, or provide an intrinsic all-prime transport.
