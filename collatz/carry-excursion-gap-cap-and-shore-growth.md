# Signed affine words → binary carry + ternary equal-count cuts

Event tape t_i with signed weight s_i 3^(b-i)2^t_i; compare two via integer carry. Zero cut implies equality of event count by v3. Nonzero excursions contain at most 2b occupied positions, with blank runs bounded by log₂(2*3^(b−1)). Cap gaps at H=2(2b−1)(1+floor(log₂(2*3^(b−1))))+2. Competitor comparison, exact valuation words, and switch costs are preserved by common blank deletion/insertion. [Proof](https://github.com/eliottcassidy2000/each-problem/commit/43b1925796d8c84e4abf50c363ec68b56c055627).

# Modular orbit saturation → translation difference

D=2, f=3x+1. D-saturation lets f^{-1}DfD^{-1} give translation by 1/3. Boundary growth controls all conjugate binary shifts, averaging gives Δ≥s(q−s)/(q⌈log₂q⌉). [Proof](https://github.com/eliottcassidy2000/each-problem/commit/13a5fe3e55f1104ddf3d8ca6eda47e19df0f8292). This retains all target residues, not ancestor heights.