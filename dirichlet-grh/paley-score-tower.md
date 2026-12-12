# Dirichlet GRH as a score bound in an unweighted regular tournament tower

**Source docket:** [Riemann hypotheses](https://github.com/eliottcassidy2000/each-problem/tree/main/riemann-hypotheses). **Companion:** [weighted triangle circulation](./triangle-circulation.md). This uses neither a zero-independence assumption nor a claim that a static Paley spectrum proves GRH.

## The dictionary

Fix a modulus q≥2, let h=φ(q), and choose P=3^(2j+1)≥h. Label h vertices of the Paley tournament on F_P by the reduced classes mod q, with any fixed injection a↦ι(a). Put S_(v,w)=χ(w−v) for the quadratic character χ, extended by 0 at 0. Use the sign bank B=S+I: its diagonal entry is +1, a mark rather than a loop. Every column b_a=B e_(ι(a)) is a vector of P binary signs.

Start with the regular Paley tournament as P marked sentinels, and grow to odd order 2P+1 by arbitrary regular two-vertex extensions. For each successive prime ℓ not dividing q, add a marked pair x_ℓ→y_ℓ. Relative to the P sentinels, prescribe the signs of arcs *from* a sentinel to x_ℓ to be b_(ℓ mod q). This is always realizable: at order 2k+1 with k≥P choose the k old vertices beaten by x_ℓ to contain precisely the prescribed negative sentinel bits, using unmarked older vertices to fill the quota. The other member has the opposite comparison to every old vertex. Every odd stage is exactly regular and only ordinary tournament arcs are used. A sentinel's running score below reads only the first vertex of each prime pair. Reading both would erase the data.

For x≥2 let w_v(x) be the signed score from sentinel v into those first vertices with prime label ≤x, and put

    z(x) = w(x) − Li(x)/h Σ_(a mod q, (a,q)=1) b_a.

Then z=Bd, where the entry of d at ι(a) is π(x;q,a)−Li(x)/h and all other entries are zero. The identity

    BᵀB = (P+1)I−J

is exact: S is skew, and the diagonal of SᵀS is P−1 while each off-diagonal equals −1 by quadratic character orthogonality. For the latter, the substitution (v−a)/(v−b) runs through the field except 1 as v avoids b, and the discarded denominator is squared. In particular B is invertible, B1=1 and

    d = (Bᵀz + (Σ_v z_v)1)/(P+1),
    ||z||² + (Σ_v z_v)² = (P+1) Σ_a (π(x;q,a)−Li(x)/h)².

This keeps the principal character: its visible mark is Σ_v z_v = π_q(x)−Li(x). Centering instead by actual prime totals would delete it. The augmented score energy is a scaled Euclidean isometry regardless of padding or label permutation.

## Exact analytic status

Dirichlet GRH, including ζ, is equivalent to requiring the augmented score energy above to be O_(q,ε)(x^(1+ε)) for every fixed q and every ε>0. The forward implication follows from the classical [conditional progression estimates](https://doi.org/10.1093/qmath/haad031). For the reverse, the identity gives the square-root-with-ε progression bound for each class. Partial summation and the O(√x log²x) contribution of higher prime powers give Σ_(n≤x) Λ(n)χ(n)=δ_χ x+O_(q,ε)(x^(1/2+ε)) by character orthogonality (absorb logarithms by starting with a smaller ε). Mellin integration extends −L′/L(s,χ)−δ_χ/(s−1) holomorphically to Re s>1/2. A nontrivial zero there would give a pole, and the functional equation excludes nontrivial zeros on the other side as well. This is the Dirichlet version only.

There is no input of L-function zeros into the construction, and no claim of a new analytic bound. The finite Paley spectrum supplies the inverse and the exact normalization, not the prime-feed cancellation. Removing the paired time order or feeding all possible residues without the actual primes changes the statement. Conversely the bare fact that every stage is regular imposes no prime cancellation, since the same completion realizes an arbitrary sequence of sentinels' legal binary columns.
