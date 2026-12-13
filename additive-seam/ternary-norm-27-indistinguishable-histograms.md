# A cubic norm gives 27 boards invisible to all ternary flat histograms

The [line-histogram collision](https://github.com/eliottcassidy2000/math/blob/60f87f8d03663adaf4b290c19474012b725e0fcb/research/odd_prime_seam_affine_flat_histogram_collision_20261213.md) can hide **three ternary digits**, not just one. On 27 rows there are **27 realizable covector boards** with the same full histogram on every named affine flat. On every line all three edge labels appear once. Each zero mask has 117 zero edges, any two masks differ on 162 edges, and all 27 can be distinguished using exactly three marked scalar edge reads or exactly six marked zero/nonzero reads (even allowing adaptivity). This family is not near the zero-free optimum.

Let E=F₂₇ as a 3-dimensional vector space over F₃. Choose c∈E with Tr(c)=1. At x put the covector z_b(x) given by
```
z_b(x)(v) = Tr(c (x+b)(x+b)^3 v^9),     b∈E.
```
Frobenius at exponent nine and the trace are F₃-linear in v. Write an edge as x=m+d, y=m−d, d≠0. Its scalar label is
```
E_b(m,d) = Tr(c [ (m+b)d^3 + d(m+b)^3 ] d^9).
```
Move the midpoint on the same line by t d, t∈F₃. The label changes by 2t·N(d), because d·d³·d⁹ is the norm in F₃ and Tr(c)=1. This slope is nonzero for every d≠0, so all line histograms are the same. A flat's pairs partition by line, proving the full collision. Pulling back along any fixed rank-three quotient extends it to every ternary rank r≥3: directions in the kernel give constant zero lines, all other line histograms stay uniform.

The change between translates is independent of the midpoint and equals
```
L_b(d) = Tr(c [ b d^3 + d b^3 ] d^9)
```
for a translation difference b. If b≠0, at d=b this is 2N(b)≠0, so the linear scalar functionals on b arising from marked edges separate all parameters. In the chart E=F₃[θ]/(θ³−θ−1), take c=2θ². The exact 27-field replay gives nine zeros of L₁(d); for b≠0, d=b u gives L_b(bu)=N(b)L₁(u). Thus exactly nine projective directions change (18 nonzero d), each with nine lines. In those lines the sole zero moves, so the mask distance is 9·9·2=162. After pullback to N rows the distance is 162(N/27)².

## How many marks repair this collision?

Pick three independent linear functionals L_.(d); the separating property proves they span. One marked scalar read for each determines b. Fewer than three trits cannot distinguish 27 boards. A zero flag asks equality to one of the three possible values of the same linear functional. Along a given direction, shifting the midpoint allows any requested equality value. Thus two flags per functional suffice. Conversely any informative first flag divides the 27 parameters into 9 and 18; five total bits would leave only four bits (16 possible continuations) on the larger branch. Therefore six are necessary and sufficient in the adaptive worst case. This is exact for this family only.

## Why this quadratic recipe stops at dimension three

For any quadratic covector assignment over F₃, the label on a line is affine in its midpoint, and its slope is a nonzero constant multiple of the cubic homogeneous form C(d)=z₂(d)(d), where z₂ is the degree-two part. In dimension r≥4, the number of zeros of C is divisible by three: sum the indicator 1−C(d)² over F₃^r. A monomial can contribute only if every variable has a positive even exponent, of total degree at least 2r>6. The sum vanishes modulo three, so there is a nonzero zero besides the origin. Thus no quadratic assignment in those dimensions has a nonconstant read on every line. No such restriction is claimed for general covector assignments.

## Exact replay (field operations, all lines, and all distances from the reference)
```js

const D=n=>[n%3,Math.floor(n/3)%3,Math.floor(n/9)%3],K=a=>a[0]+3*a[1]+9*a[2], m=x=>(x%3+3)%3;
const add=(a,b)=>K(D(a).map((v,i)=>m(v+D(b)[i])));
const sc=(a,k)=>K(D(a).map(x=>m(k*x)));
function mul(a,b){const x=D(a),y=D(b),f=[0,0,0,0,0];for(let i=0;i<3;i++)for(let j=0;j<3;j++)f[i+j]+=x[i]*y[j];for(let j=4;j>=3;j--){f[j-3]+=f[j];f[j-2]+=f[j];}return K(f.slice(0,3).map(m));}
function pow(a,n){let b=1;for(let i=0;i<n;i++)b=mul(b,a);return b;}
const tr=a=>add(add(a,pow(a,3)),pow(a,9));

const neg=x=>sc(x,2), sub=(a,b)=>add(a,neg(b)), B=18;
if(tr(B)!==1)throw Error("trace");
const label=(x,y,b)=>{
 const u=add(x,b),v=add(y,b),d=sub(x,y);
 return tr(mul(B,mul(sub(mul(u,pow(u,3)),mul(v,pow(v,3))),pow(d,9))));
};
const z0=[];for(let x=0;x<27;x++)for(let y=x+1;y<27;y++)z0.push(label(x,y,0)===0);
for(let b=0;b<27;b++){
 let w=0,i=0,diff=0;
 for(let x=0;x<27;x++)for(let y=x+1;y<27;y++){
   const z=label(x,y,b)===0;w+=z;diff+=z!==z0[i++];
 }
 if(w!==117||diff!==(b?162:0))throw Error([b,w,diff]);
 for(let x=0;x<27;x++)for(let d=1;d<27;d++){
  const y=add(x,d),z=add(y,d);
  if(new Set([label(x,y,b),label(y,z,b),label(z,x,b)]).size!==3)throw Error("a line");
 }
}

```
