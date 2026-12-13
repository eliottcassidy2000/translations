# Mixed signed/squared score laws ↔ forest path sets and Prüfer fibers

For any independently oriented forest, the exact law of signed ports' net scores and squared nonports' scores is equivalent to the named degree sequence and the set of names along every path between ports (including the fact of disconnection). This does not recover the order along those paths. With a connected tree, these data recover the weighted core spanned by the ports, up to permuting anonymous-in-order subdivision names. Outside attachments are still free subject to the named degrees.

On the core C let r_v be the residual degree needed at core vertex v, let R=Σr_v, and let t be the number of outside vertices. The fibre size factors as one factorial per core chain, times R(t−1)! / (∏r_v! ∏_(w outside)(d_w−1)!) when t>0. With no outside vertices use attachment factor 1. The contraction that proves this formula gives exact edge predictions **if the prior is uniform on labelled trees**, conditioned on the reported law:

- Two outside names x,y have edge probability (d_x+d_y−2)/(t−1) for t≥2.
- Core name v and outside name x have edge probability (r_v/R)(R+d_x−2)/(t−1) for t≥2.
- On a core edge subdivided by l≥1 unknown-order names, an endpoint touches a specified interior name with probability 1/l; two specified distinct interior names are adjacent with probability 2/l. Other core adjacency is either forced or impossible from the recovered skeleton. For t=1 the attachment is deterministic: the unique outside name is a leaf and the single residual slot fixes its neighbor.

The first two claims use the fixed-degree Prüfer tree: on N≥3 labels of degrees D_i, the chance of edge xy is (D_x+D_y−2)/(N−2). Contract xy and distribute the merged vertex's neighbors to x and y with sizes D_x−1 and D_y−1; the resulting count divided by the uncontracted Prüfer count is exactly that ratio. At the core contraction, the neighbors of the contracted root are assigned to the individual core vertices by a uniform partition into their residual degrees. These are predictions conditioned on an exact law, not finite-sample confidence statements and not a cyclic-graph theorem.

[Proof and replay](https://github.com/eliottcassidy2000/math/blob/6df0a33f1e4c2c8af181336ea272b61997751797/research/fermat_arbitrary_port_forest_law_and_prufer_fibers_20261213.md) · [Independent arbitrary-port tree proof](https://github.com/eliottcassidy2000/math/blob/1115dcf817681295df78825959765cd0ff3ed4f8/research/littlewood_tree_signed_score_arbitrary_ports_fiber_formula_20261213.md)
