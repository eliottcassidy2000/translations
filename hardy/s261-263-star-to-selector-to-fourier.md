# S261–263 translation card

- Star/Ferrers: fixed weight Y controls positive slack; terminal Y=2^d-1 uniquely minimizes at d>=2 when X=0. The least significant bit is required at the boundary. Source [S261](https://github.com/eliottcassidy2000/each-problem/commit/9d12502a3bf87e2957edef4544f80eb2b41b2155).
- Conflict hypergraph: directed-cycle intersection is a physical packing constraint. Connected triangle-only overlap with >=3 addresses requires additional longer cycles, so an abstract matching-free conflict cannot be compiled without leakage. Source [S262](https://github.com/eliottcassidy2000/each-problem/commit/7a5acea84a04372dfa33cdab4f6e9d84565847cd).
- Fourier/binary metagraph: a universal 2^a filter erases length modes but not graph isomorphisms. At m8 four physical types have one scalar polynomial; distinguish by converse and stabilizer. Source [S263](https://github.com/eliottcassidy2000/each-problem/commit/e244a83a16b5b402f898f9c6c4eda8449d53922e).

No direct inverse to unrestricted Chan–Pak counts.
