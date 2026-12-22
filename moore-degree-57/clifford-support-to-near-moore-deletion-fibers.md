# Fixed Clifford orientation support → extremal graph → unique Moore completion

Source representation: codimension-two noiseless named-support bank with trusted Gram and a fixed even Clifford rank. Each omitted (m−2)-support corresponds bijectively to one complementary pair. The rainbow-cover condition is exactly absence of triangles and quadrilaterals in the omission graph ([Kaczynski](https://github.com/eliottcassidy2000/math/blob/5fbfd6bf4f19a3cae3236107bca827daef5e4412/research/kaczynski-clifford-chiral-fibers-fixed-support-moore-graph-mondrian.md)).

New exact map: for m=q²+1 and at most r<q/2 fewer omitted pairs than nq/2, the omission graph uniquely completes to a Moore graph. Read its actual deficiency matrix and private-neighbor unit columns. The inverse deletes r named edges of a Moore graph; vertices/marks are preserved. Hence on fixed labels the count is binom(nq/2,r) times Moore-graph count. Unlabeled examples instead require orbit counting. At q57, bank sizes 5,187,001 through 5,187,028 cannot be optima; if no Moore graph then ≥5,187,029. [Proof](https://github.com/eliottcassidy2000/math/blob/4b5c9bb06da0c1b8dc200a92b95c640df2f79ba5/research/heraclitus-moore-57-twenty-eight-edge-gap-convex-degree-cap.md).

Not preserved: this equivalence does not extend to arbitrary mixed reads, corrupted readings, or codimension other than two. Missing step: decide Moore-57 existence; no assumption on its automorphisms yields a general answer.


## Deficit 29 closure
[Independent two-bad row capacity and proof ledger](https://github.com/eliottcassidy2000/math/blob/0bb9d38d9b83666443118666c1817f13d317a825/research/heraclitus-moore57-deficit29-final-two-bad-row-capacity-exclusion.md): same deletion-fiber identity now applies at r=29, i.e. 92,596 edges; nonexistence implies ex≤92,595 and the Clifford read tariff≥5,187,030. [Consolidated audit](https://github.com/eliottcassidy2000/math/commit/349c233ee161db5670fd2a866c435abe5241c2ec). Not an existence decision.
