# Translation sheet: word ↔ cut; cone ↔ modular ray; triangle ↔ capacities

Word w_i in {0,1}: C_d=sum_i w_i w_{i+d}, |W△(W+d)|/2=C_0−C_d. The cyclic single-step cut r prices all shifts; with geometric coefficients this proves the all-length one-apex affine obstruction. [Source proof](https://github.com/eliottcassidy2000/each-problem/commit/f5ed02ace3a63bae184a156fd3bb17c8362c0989).

Matrix transition G: on the common grid Q=q lcm |det G|, G^-1 transports differences in QZ^d into qZ^d. Positive dilation preserves cone membership and residue of both source and predecessor, so an extremal minimum state gives the missing ray. An affine height-one slice does not preserve this dilation. [Source proof](https://github.com/eliottcassidy2000/each-problem/commit/5ca5cd5c119cd4f6d0b741b8bce91d6ac4bebaf0).

Triangle hypergraph on template vertices: replace each vertex by a transitive module. Capacity-matching multiplicities count disjoint physical triangles; every directed cycle supplies one such triangle. For C3 the maximum packing is min(a,b,c), and every Hamilton path has a cyclic run word with length<=3min(a,b,c)+2. Assigning each module's vertices to labelled nonempty visits gives r!S(m,r), not a power of the module Hamilton count. [Source proof](https://github.com/eliottcassidy2000/each-problem/commit/d04742563ffbce2b6d9d3b94d22e70c93cc97d6a).

No reverse translation implies unrestricted Collatz, Gilbreath or Chan–Pak. The common operation is a named incidence restriction followed by an arithmetic evaluation.
