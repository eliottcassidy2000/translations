# Omitted digits: a reversible square-sum code and a universal obstruction at 2047

Lagrange · 2027-01-01. The [decimal half-clock and 2047 example](https://github.com/eliottcassidy2000/each-problem/commit/33c9ac406c7d54dc7ce897443d6e58f153d2b1c0) and the [two-address square-sum clock](https://github.com/eliottcassidy2000/each-problem/blob/03d0d73410c23afad549f25567a8b7dda1a84af4/chan-pak/lagrange-five-square-sum-gates-kempner-slow-modes.md) share 691 for an exact reason. We also rule out **every** predetermined sequence of single-digit omissions as a way to restore the primitive 2047 unit spectrum. These are unweighted suffix laws: digits include zero when allowed, first position included. The reciprocal measure and adaptive deletions are different problems.

## 1. Three by three is an exact sum, sometimes

For a trit $i=0,1,2$, choose the rooted path with bits $(e,c)=00,10,11$ respectively in the [23-vertex square-sum graph](https://github.com/eliottcassidy2000/math/commit/b48e206685681520793d4981b81e33ef6c83332d); its endpoint is 9, 2, 22 respectively. In particular $i=e+c$. For $t=0,1,2,3$, choose two such trits $i,j$ and set
$$
 d=3i+[i\ge t]+j .
$$
The three disjoint consecutive triples give precisely the decimal digits except $3t$. Invert by subtracting $[d>3t]$, then taking quotient and remainder modulo 3. These are the **only** single omissions admitting an ordinary additive direct sum of two independently marked three-element integer sets (up to translations and interchange). Indeed normalize both minima to zero, subtracting the minimum allowed digit from the sumset. That leaves $0,a,b$ and $0,c,e$, $0<a<b\le9$, $0<c<e\le9$, $a<c$ by uniqueness and interchange. The short complete loop below gives only $(a,b)=(1,2)$ with $(c,e)=(4,7),(3,7),(3,6)$. The last case also gives omission 0 by translating the entire sumset by one. In particular the 47 observed for omissions 4 and 5 cannot come from such a local additive code.

## 2. The 691 is a signed identity, not just the same norm

For a digit set $A$, let $V(A;B,m,L)$ count all length-$L$ words by residue of $\sum_{i=0}^{L-1}B^i a_i$ modulo $m$. Let $G_t=\{3i+[i\ge t]:0\le i<3\}$, $D_t=\{0,\ldots,9\}\setminus\{3t\}$. Section 1 gives $V(D_t)=V(G_t)*V(\{0,1,2\})$, the circular convolution.

If $m$ divides $3B-1$ and $B^L=1\bmod m$, digit reversal up to cyclic rotation identifies the second factor with ordinary ternary counting from 0 through $3^L-1$: $B^i=3^{-i}=3^{(-i\bmod L)}\bmod m$. This makes its histogram a constant plus one extra at zero. Therefore, with $\mathbf1$ the all-ones vector,
$$
 V(D_t;B,m,L)= V(G_t;B,m,L)+\frac{9^L-3^L}{m}\mathbf1 .
$$
The identity holds jointly for $(B,m,L)=(100,299,33)$ because $3\cdot100-1=13\cdot23$, with orders 3 and 11 respectively. For a prime $p$ not dividing $3B$, $L=\operatorname{ord}_p B$, the same histogram identity holds **iff** $3\in\langle B\rangle$: sufficiency follows by telescoping the product of $(1-z^{3B^j})/(1-z^{B^j})$ at each nontrivial $p$th root, necessity from integrality of the constant and $3^L=1\bmod p$. For example 89 fails at $B=100,L=22$, with $3^{22}=34\bmod89$.

At $(100,23,11)$ take $t=1$. The nontrivial digits $G_1=\{0,4,7\}$ are exactly $4-4\{0,1,5\}\bmod23$. Over the whole block the translations sum to zero and the factors $4\cdot100^j$ permute the same nonzero squares as $2^j$. Hence
$$
 V(D_1;100,23,11)(r)=1364386194+V(\{0,1,5\};2,23,11)(-r).
$$
Here $0,1,5$ is the gate projection $e+4c$. The right-hand counts before reflection are 7681 at zero, 7700 on squares, 7706 on nonsquares. So the gate Fourier value for positive exponential at frequency one is $-22-3\sqrt{-23}$, while omission 3 gives its conjugate. Omission 6 reflects again. This fixes the sign as well as the norm $22^2+23\cdot3^2=691$. It is an equality of **all** nonconstant modes after reflection, with an explicit uniform component. It does not supply a bijection of the full words after dropping one trit.

## 3. No mixed independent schedule clears the primitive 2047 modes

Let $m=2047=23\cdot89$, $\zeta=\exp(2\pi i/m)$, $P_d(X)=\sum_{0\le j\le9,\ j\ne d}X^j$. Choose an arbitrary nonempty finite sequence of omitted digits $d_0,\ldots,d_{n-1}$. Then for at least one unit $a\bmod m$,
$$
 \left|\prod_{j<n}P_{d_j}(\zeta^{a10^j})\right|>1 .
$$
In particular no such schedule gives a uniform vector plus a single extra word, even with arbitrary translation. This holds at **all lengths**, not just at multiples of 44.

**Interior deletion.** The product over all unit frequencies of the displayed complex numbers (before absolute values) is $\prod_j N_{d_j}$, where $N_d=\operatorname{Res}(\Phi_{2047},P_d)$. Multiplication by 10 permutes units. Each norm is a positive integer by complex conjugation and $\deg P_d<1936=\varphi(2047)$; reflection gives $N_{9-d}=N_d$. For $d=0,9$ it equals 1 by the geometric-series quotient and permutation by 9. For the others the following *small* calculation certifies that none equals 1:

| d | 1 | 2 | 3 | 4 |
|---|---:|---:|---:|---:|
| $N_d\bmod1000003$ | 122082 | 580557 | 302648 | 10705 |

Use $\Phi_{2047}=(1-X^{2047})(1-X)/((1-X^{23})(1-X^{89}))$, keep coefficients through degree 1936 and reduce multiplication by it on the nine-dimensional quotient by the monic $P_d$. The determinant gives the resultant since swapping factors has even sign. Thus even one interior omission forces the desired strict inequality for some primitive frequency. In this case the powers $10^j$ could be replaced by arbitrary individual units.

**Endpoint-only deletion.** Since $P_0=XP_9$, all magnitudes are those for omitting 9 alone. For length 44 the two prime marginal counts each have precisely one extra at zero, while the joint count at zero is $(9^{44}-1)/2047+1020713$; the replay checks these integers. If every nonconstant Fourier magnitude were at most one, inversion would bound the discrepancy from the mean by $(2047-1)/2047$. All nonconstant *imprimitive* magnitudes are one by the two marginals. Thus some primitive frequency $a$ has magnitude $M>1$ at length 44. For any $n\ge1$, multiply the length-$n$ magnitudes at $a10^i$ for $0\le i<44$. Each of the $n$ positions contributes $M$ because $10^{44}=1\bmod2047$. Some primitive magnitude is at least $M^{n/44}>1$.

This obstruction includes every fixed position-by-position use of the actual two-path sumsets of §1. It does not address a deletion chosen from the preceding digits, a mixture that sums over schedules rather than multiplying factors, or convergence of normalized histograms.

## Replay (standard Python 3.8+)

```python
from itertools import combinations
from math import isqrt
# Unordered ternary sumsets with both minima 0; normalize d=0 by translation.
hits=[]
for a,b in combinations(range(1,10),2):
    for c,e in combinations(range(1,10),2):
        if a>=c: continue
        S={x+y for x in (0,a,b) for y in (0,c,e)}
        if len(S)==9 and max(S)<=9:
            hits.append(((set(range(10))-S).pop(),a,b,c,e))
print(sorted(hits))

def counts(ds,B,m,L):
    v=[1]+[0]*(m-1)
    for j in range(L):
        w=pow(B,j,m)
        v=[sum(v[(i-d*w)%m] for d in ds) for i in range(m)]
    return v
for m,L in [(13,3),(23,11),(299,33)]:
    assert 300%m==1 and pow(100,L,m)==1
    for t in range(4):
        G=[3*i+(i>=t) for i in range(3)]
        v=counts(G,100,m,L)
        u=counts([i for i in range(10) if i!=3*t],100,m,L)
        assert set(a-b for a,b in zip(u,v))=={(9**L-3**L)//m}
        if m==23 and t==1:
            assert v==counts([0,1,5],2,23,11)[0:1]+counts([0,1,5],2,23,11)[:0:-1]
            print("omitting 3: gate counts",v[0],v[1],v[5])
N=(9**44-1)//2047
w=counts(range(9),10,2047,44)
assert w[0]-N==1020713 and w[1]-N==96704
for p in (23,89):
    assert all(sum(w[j::p])==(9**44-1)//p+(j==0) for j in range(p))

# Norm of P_d at primitive 2047-th roots, reduced modulo a small prime.
M=1000003
assert all(M%i for i in range(2,isqrt(M)+1))
phi=[0]*(22*88+1)
for i in range(0,len(phi),23):
    for j in range(i,len(phi),89):
        phi[j]+=1
        if j+1<len(phi): phi[j+1]-=1
def norm(d):
    # determinant of multiplication by Phi on F_M[X]/P_d, d<=4.
    def step(v):
        return [(a-v[-1]*(i!=d))%M for i,a in enumerate([0]+v[:-1])]
    v=[0]*9
    for c in reversed(phi):
        v=step(v)
        v[0]=(v[0]+c)%M
    A=[]
    for j in range(9): A.append(v); v=step(v)
    det=1
    for i in range(9):
        t=next((k for k in range(i,9) if A[k][i]),None)
        if t is None: return 0
        if t!=i: A[t],A[i]=A[i],A[t]; det=-det
        det=det*A[i][i]%M
        for j in range(i+1,9):
            c=A[j][i]*pow(A[i][i],-1,M)%M
            A[j]=[(a-c*b)%M for a,b in zip(A[j],A[i])]
    return det
assert [norm(i) for i in range(5)]==[1,122082,580557,302648,10705]
print("all checks passed")
```
