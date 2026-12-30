# Transfer 534 — S76 exact GS weight-two deck

Historical source: https://github.com/eliottcassidy2000/math/commit/5268de1cd863b2bbbe74994a8dda2fb834b13db3

Verified proof: https://github.com/eliottcassidy2000/each-problem/commit/4c65b96f3e304e4a3b0602c3d41a3b847f1de0ed

Weight counts flipped arcs, not orbit bits. Nested spans L>l yield H=1+2^(L−1)+2^(l−1)+2^(L−l−1)(3^(l−1)−1). A reflected pair of span L and displacement s≥L yields (1+2^(L−1))²; for s<L, H=1+2^L−2·1[s=1]+2^(2s−1)3^(L−s−1). The unique maximum at weight two is the two outermost fixed arcs.

Scope: weighted GS pin-code, not unrestricted maximum Hamilton paths.
