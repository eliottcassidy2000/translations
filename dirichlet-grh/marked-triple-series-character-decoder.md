# Dirichlet GRH ↔ conductor-complete marked triple Dirichlet scores

[Proof and replay](https://github.com/eliottcassidy2000/math/commit/fd9b376048a83bd673419ffd535e0a1ad1fbcec8).

**Objects.** For positive integer half-gap g and mark a distinct from 0,g, use the literal Hardy–Littlewood triple singular series S({0,2a,2g}) divided by 2S({0,2}). Weight g by g^-s; average the mark a with a character/Fourier read. This is an integer Euler-product model, not a prime count.

**Forward map.** With no extra indicator, additive Fourier at odd squarefree q and primitive character projection yield a nonzero Gauss multiple of D_χ(s)=sum C(g)χ(g)g^-s where C(g)=prod_{p|g,p>2}(p−1)/(p−2). To retain arbitrary conductor q, add the single symmetric congruence bit J_q(g,a)=1[a≡0 or g mod q], and retain χ(a). The exact coefficient of the character average is c_q C(g)χ(g), c_q=q^-1 prod_{p|q,p>2} p/(p−1). The two endpoint classes count once if coincident. The pure prime-level factors without the bit discard higher prime-power Fourier frequencies.

**Inverse map and scope.** Divide by c_q and the product G_χ=prod_{p>2}(1+χ(p)p^-s/(p−2)), holomorphic and nonzero on Re(s)>0. This recovers L(s,χ) exactly in that domain. Therefore the critical-strip zero condition is equivalent to Dirichlet GRH for the entire primitive family (principal mode separately unweighted; imprimitive factors have no new zeros in the open critical strip). No zero location is established. The marked read also continues meromorphically to Re(s)>−1 with exact natural boundary at −1, separate from the critical strip.

**Other representation.** [Three interior marks and a universal exterior phase decoder](https://github.com/eliottcassidy2000/math/commit/58016febb5a8bbefc9353e8ed369ff384ae2b787) recover finite gap labels; [marked regular tournament GRH](regular-unweighted-tournament-operator-norm.md) is a different exact observer. No claim that the local tuple score identifies actual consecutive primes, true Frobenius geometry, or a global shtuka.
