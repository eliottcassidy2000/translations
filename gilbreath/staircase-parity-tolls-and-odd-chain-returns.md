# Gilbreath → two-diagonal toll paths and deterministic odd returns

Use the two endpoints of each input interval as coordinates. A path extends an endpoint at a time; the parity of its skipped sibling is a toll determined directly by Lucas's rule. The least toll gives the best remaining height among paths from a leaf, and therefore an upper orange cover. [Proof](https://github.com/eliottcassidy2000/math/commit/8dd8593a7355d954590f5319f6eb00bdfdf19125).

Read odd cells differently: follow their unique odd parent, without choosing the larger parent. In half-grid coordinates the even siblings are reflected updates. Separate the initial height from restarts due to larger even siblings; subsequent tolls can cancel both. [Exact odd-chain ledger](https://github.com/eliottcassidy2000/math/commit/1a74ddb05993688279e382a30441cdaea6cca3ad).

Neither translation supplies the required uniform estimates for actual prime gaps.