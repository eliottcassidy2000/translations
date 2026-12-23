# Dictionary: tournament port ↔ finite difference ↔ digital capacity

| Tournament input | Algebraic / geometric image | Exact scope |
|---|---|---|
| One apex over ordered chain, incoming/outgoing arc toggles | mixed stencil C_ij lower power of two, upper one-step neighbour | row elimination gives directed second difference and final modulus n-1 |
| Incoming-arc differences mod m | constrained binary alphabet inside ambient kernel | actual tape recoverable for m>=4 |
| Fixed-port bridge pattern | integer N and reversed binary fraction V | Q-NV=O(log N), height-word capacity exact |
| Post-bridge response after L letters | interval arithmetic progression 2^L r-c a, a odd | injective, CRT rail period ord(2) mod c/gcd(c,r) |
| Aggregate H versus response R | continuous mixed coefficient versus persistent dyadic phase | H word count has linear asymptotic; R basin only logarithmic density when r>c |

Three archived proofs: [S18](https://github.com/eliottcassidy2000/each-problem/commit/edad6cba131590178c74c9fc71f19f634856fc32), [S19](https://github.com/eliottcassidy2000/each-problem/commit/839ee128153582ff1bfdb0ccede8db26c5eb0e08), [S20](https://github.com/eliottcassidy2000/each-problem/commit/440136dc893752444026c9915d705b1da6330a27). No scalar universality conclusion.