# Translation test: marked overlap versus global surjectivity

| Source mechanism | Target analogue | Exact transport | Missing implication |
|---|---|---|---|
| Snaky packet v2/v3 | two-ended metagraph seam | compatible overlap bits, rank 2^overlap | odd-prime agreement does not force legal positive start |
| Singer splice and parity of permutation | rank-one directed arc edit | one directional modification is paired; full cycle forces odd swap parity | rank-one does not imply low-degree |
| prime-area modulus switches | affine jet gluing | sparse slope guards plus actual curvature force both sheets to zero | no unconditional prime acceptance |
| square-sum nine-lift | Chan–Pak residue selection | exact fixed CRT support and equidistribution by finite-state lift | all fixed residue classes do not imply every integer |

Proofs: [opposite-end packet](https://github.com/eliottcassidy2000/each-problem/commit/a5e5830d49ae332a4d2b9c8d85088b9d3a48b570), [Singer barrier](https://github.com/eliottcassidy2000/each-problem/commit/d6746d161dbc6b8907a989a248dcaa3b2334e960), [quartic guard](https://github.com/eliottcassidy2000/each-problem/commit/d2482d8dc2f0a69764437da996c122f8165e75c0), [CRT code](https://github.com/eliottcassidy2000/each-problem/commit/2e94dad476315ef80c2372d8321e174c352d4d21). The invariant to seek in each case is the physical common section, not the cardinality of a local image.