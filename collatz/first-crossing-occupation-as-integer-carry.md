# Syracuse inverse first crossings as an integer carry process

[Problem and all moments](https://github.com/eliottcassidy2000/each-problem/commit/4930107cf606e3b9ee9ed4a604476b5e452146d6) · [Generic conditional-count lemma](https://github.com/eliottcassidy2000/abstract-structures/commit/61bafdec40d29546511e0f44be9ea353e6cbfef9)

**Forward translation.** For b₁,…,b_j positive, maintain (j,S,C), initially (0,0,0). Appending b takes it to (j+1,S+b,2^b C+3^j). The cylinder on the terminal ternary input z is exactly 2^S z≡C mod 3^j. First crossing of a rational gain threshold u≥1 means 3^j>u·2^S for the first time. These comparisons use only integers after clearing the threshold denominator.

**Inverse.** At j≥2 the old numerator is odd. Thus b=v₂(C−3^{j−1}) and one subtracts the last term and right-shifts by b to recover the old numerator; subtract b from S as well. At j=1 the remaining exponent is S, and C must be 1. Replay and check all prefix inequalities. So a *full* state in the image is an invertible encoding; the residue by itself need not be.

**Exact cutoff register.** With e=log₂u the weighted occupation Σ_{i≤j} 3^i/(u·2^{S_i}) is exactly 3C/(u·2^S), including for nonterminal prefixes. Thus the occupation test A≤B is a single integer comparison 3C≤Bu·2^S for rational B. On a fixed cylinder at fixed (j,S) the admissible numerators are in one arithmetic progression of spacing 3^j. This yields the conditional count bound without adding a real-valued history coordinate.

**Lost information.** Projecting a hit to one bit loses even nested witnesses: at u=1, z≡20 mod 81 admits both (1) and (3,1,1,1). The arithmetic encoding does not bound how deep to search for an individual integer. The [physical transfer](https://github.com/eliottcassidy2000/each-problem/commit/c733721f2f773700ebb6c15f34f1c89746044f54) uses a separate tightness argument and only gives distributional convergence.
