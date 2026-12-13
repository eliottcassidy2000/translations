# The sharp proper-coset label budget is a field spread

The [hyperplane register](https://github.com/eliottcassidy2000/math/commit/17375d56c50f9501b06fc29b6ae8ad20a6cd24e2) is optimal if every quotient is required to have rank one. When larger proper coset orbits are allowed, the exact elementary-abelian budget is smaller. Let E=F_p^r, r≥2, and observe fields of a Galois extension with group E through cosets E/H with H nontrivial. Working in the positive character-coverage model, the least total number of observed labels sufficient to detect all characters is

    p^r + p^ceil(r/2).

Including a free orbit would trivially reduce the budget to p^r. With no free orbit, the bound displayed above is exact.

## Lower bound: split at the largest observed subspace

The character set of E/H is the annihilator W=H^⊥ in the dual F_p^r. Each proper subspace W costs |W| labels, and coverage means their union is the whole dual. Take a largest observed U of size A=p^d. Every other W has |W∩U|≥ |W|·A/p^r by the projection to the quotient by U. To cover the p^r−A points outside U thus costs at least p^r among the other subspaces. Total cost is at least p^r+A.

A second bound counts nonzero points: each subspace has at most A points and therefore contributes at most a fraction 1−1/A of its cost as nonzero points. Total cost is at least (p^r−1)/(1−1/A). If d≥ceil(r/2), the first bound suffices. If A=1, no nonzero character is covered. Otherwise, when d<ceil(r/2), the second bound is strictly above p^r+p^ceil(r/2): writing B=p^ceil(r/2), one has A·B≤p^r and B>A, so (p^r−A)/(A−1)>B. Thus no register below the displayed cost covers.

## Construction: the complementary subspaces are multiplication graphs

Put t=ceil(r/2), s=floor(r/2), K=F_(p^t). View the dual as K⊕V for an s-dimensional F_p-subspace V of K. Use U=K⊕0 and the p^t subspaces
```
W_a = {(ax,x): x∈V},   a∈K.
```
For x≠0, every (y,x) belongs to exactly one W_a, by division y/x. The subspaces partition the nonzero points; total cost is p^t+p^(t+s). The construction is not asserted to be the only optimal cover.

The exhibited partition gives the exact character identity Σ_W χ_(E/W^⊥)=reg_E+(#W−1)·1. The corresponding positive Dedekind product has the same off-line zero set as the closure zeta by this identity and Aramata–Brauer. Missing any character leaves its formal nonnegative zero order unconstrained by the observations, so the covering lower bound applies in the stated proof model. The actual prime-side inequality remains unproved.
