# A203069 → fixed-gap prime-pair counts

**Exact local map; asymptotic counting formula with a controlled exceptional set.** Cross-link: [each-problem/twin-primes](https://github.com/eliottcassidy2000/each-problem/tree/main/twin-primes). A203069 is the [OEIS odd-composite greedy walk](https://oeis.org/A203069). Its finite window keeps used labels and the results of repeated composite queries; it does not replace primality by a periodic state.

A single isolated odd prime swaps two nearby labels. A cluster of two primes at gap 2, 4 or 6 contributes respectively 2, 5 or 2 displaced positions, while larger gaps contribute four independently. A sieve bounds the exception from three or more close primes. Thus if P_g(Y) counts prime pairs at gap g with the smaller prime at most Y, the count of displaced positions through X is
```
2 pi(2X) − 2 P_2(2X) + P_4(2X) − 2 P_6(2X) + O(X/log³ X).
```
The count of displacements larger than two is 2P_2(2X)+P_4(2X)+O(X/log³ X). This is a forward relation from prime pairs to permutation marks, not a proof that any fixed gap occurs infinitely often or a stable inverse to P_2 alone. In another direction a two-prime CRT proves coverage for every positive exponent in the odd-composite power-sum walk, without proving any bound on its displacement.

[Full proof](https://github.com/eliottcassidy2000/math/blob/c07ef0ffb127f73c3689d700820d21c2af9c2295/05-knowledge/results/ramanujan_a203069_second_order_prime_gap_signature_20261213.md) · [65 exact local profiles](https://github.com/eliottcassidy2000/math/blob/4bb4782c43e044dc89a4a717df75f6de61d8e503/research/replays/a203069-second-order-prime-gap-signature.mjs).


**Partial inverse.** At a clean frontier with a(n−1)=n−1, a +4 displacement detects a twin pair exactly. Without that mark, counts of +4 and −4 read P_2 and P_2+P_4 respectively up to the third-order exceptional term. This is a count with a controlled error, not a twin-prime lower bound.