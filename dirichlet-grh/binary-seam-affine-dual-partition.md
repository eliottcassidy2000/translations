# The binary seam lift is an affine partition in the dual chart

The [binary tournament lift test](https://github.com/eliottcassidy2000/math/commit/62ad8693ff075c87f6666baf332a8b9e1f9ed8cd) of a mixed optimum has an exact dual formulation. Let V be the 2e-dimensional binary quotient, and let U_i, i=1,…,2^e, denote the projected small rows. Each U_i has dimension e. Each pair meets in a distinct nonzero point v_ij and no nonzero point lies in three rows. Assign a linear functional b_i on each U_i. Its physical lift is legal precisely when b_i(v_ij)+b_j(v_ij)=1.

For each i form the affine flat
```
A_i = { φ∈V* : φ|U_i=b_i }.
```
The lift is legal if and only if the A_i partition V*. Each A_i has size 2^e. Two systems of restrictions have a common extension exactly when they agree on U_i∩U_j: if they do, first extend to U_i+U_j and then to V. Thus legal edge comparisons give pairwise disjoint flats, and their volumes sum to the whole dual. Conversely a partition forces all the edge comparisons. The unique sink in the tournament after changing the seam splitting by φ is the index of the affine cell containing φ. Each possible sink is reached by exactly 2^e splittings. In particular the sink is not a globally distinguished row, even when the physical lift is fixed.

## The Fourier defect is supported only on physical intersections

For an arbitrary proposed lift, the Fourier transform on V* of the sum of the cell indicators has value 2^(2e) at frequency zero. At a nonzero v its value is exactly
```
2^e Σ_(i:v∈U_i) (−1)^b_i(v).
```
Indeed the annihilator of the direction U_i^⊥ is U_i. In the mixed-cover model every point in the union of small projections occurs in exactly two of them, so the nonzero coefficient at v_ij is either zero (legal contact) or ±2^(e+1) (duplicated lift at one end and missing at the other). Parseval gives the exact identity
```
Σ_(φ∈V*) ( #{i:φ∈A_i} − 1 )²
    = 4 · #{illegal edges ij}.
```
Thus the squared error of the entire affine dual covering is precisely a local violation count. This is a reversible translation between lift constraints and a tiling condition for the dual space, not an existence claim. It keeps both the incidence labels and the shared sign, which an unmarked complete graph alone forgets.
