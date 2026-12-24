# C3/Paley7 factor word ↔ parity automaton ↔ separated real address

From [S268 extension](https://github.com/eliottcassidy2000/each-problem/blob/415717e2a5be6ac168735e4bb2e94387f0b58335/tournament-metagraph/nemenyi-s268-complete-parity-word-decoder.md).

| Carrier | Retained state | Exact operation |
|---|---|---|
| Lexicographic tournament factors | word w, N=prod factor orders | append C3 or Paley7 |
| F2 adjacency dynamics | quadratic elementary-divisor multiplicity a | append 3: (N,a)→(3N,a+N); append 7: (N,a)→(7N,a) |
| Normalized real address | x=a/N | append 3: x→(x+1)/3; append 7: x→x/7 |

Last letter is read by separated intervals [1/3,1/2) versus [0,1/14). N supplies exact denominator and removes initial-seven ambiguity. Reverse iteration reconstructs every literal factor. The infinite reversed-word attractor has separated cylinders and dimension s defined by 3^-s+7^-s=1.

Boundaries: full F2 similarity is faithful in this two-factor grammar, not for arbitrary tournaments; x alone omits initial 7s; no claim about arbitrary H counts or Collatz. Relation to decimal 6/7 tails and Zeckendorf is a shared separated-address mechanism, not equality of their numbers.

Independent finite controls: exact integer decoding of all 131071 binary factor words through length16 (including empty).
