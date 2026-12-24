# Staged three-start probability → hidden partition observer

Source: [Plasma polynomial sample theorem](https://github.com/plasma-ai/collatz/blob/356812b5f350b4c518d42897b2b8d17495ff7754/paper/parts/p02_two_starts/polynomial_samples.tex#L1-L260). Three equal top-degree starts independent to a and coalescing together until D have r=√(a/D). In the model pair association q=1−(2/π)arcsin r, all-three association T=1−(6/π)arcsin(r/2); exactly specified pair q−T, all singleton 1−3q+2T.

Map: assign independent labels by blocks. Fair binary assignments erase T once q fixed; full three-bit joint law is then independent of T. For Bernoulli(p), p≠0,1,1/2, the centered third moment divided by p(1−p)(1−2p) recovers T. Uniform alphabet d≥3: all-mark-equality coefficient of T is (d−1)(d−2)/d². This gives an exact third-order identifiability test, not an inference from binary parity.

Inverse requires known mark law and the stated exchangeable three-start setting. Arithmetic polynomial observations follow only under the source theorem. Fixed-lag shared-parity chain and actual Collatz convergence remain distinct.

[Proof and archive roots](https://github.com/eliottcassidy2000/each-problem/commit/742c9228b18a449f5931ed8b9d76f12e57835e96); [HYP-9241 fixed-lag comparator](https://github.com/eliottcassidy2000/math/blob/ce1e9c0dd7478ab275d7afb8f291e7ea63146217/05-knowledge/hypotheses/HYP-9241-pair-independence-product-law-for-collatz-translation-partners.md).
