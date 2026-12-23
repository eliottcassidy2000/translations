# RH ↔ one continuous prime-only monotonicity test

For k(u)=(1-u)_+ take its multiplicative convolution K=k*k. The normalized first-prime score B(X)=X^{-1}sum_p log p K(p/X) has derivative X²B'(X)=sum_p log p L(p/X), L(u)=(1+2u)log u+3(1-u) on [0,1]. Its Mellin transform (s−1)/(s²(s+1)²) cancels the main pole but no off-critical zero. RH iff B eventually nondecreases, and under RH B'(X)≥(4/9−C^{3/2}/sqrt2−o(1)) X^{-3/2}, C=2+EulerGamma−log(4pi). [Proof](https://github.com/eliottcassidy2000/each-problem/commit/687b8e4e1d55c4b958407b4843e7c5cf90077008).

Preserved: actual signed prime weights, arbitrary multiplicative comparison ratios, pole detection. Changed: twice-integrated smoothing gives an all-small-ratio comparison rather than merely fixed doubling. The conditional bound is uniform in q>1 even q→1. The unproved direction is unconditional positivity of the derivative, not graph conditioning.
