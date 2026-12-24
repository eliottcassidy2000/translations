# Hamilton-word tournament language ↔ named Boolean cut rectangles

[Full proof and finite census](https://github.com/eliottcassidy2000/each-problem/commit/275a44345aa7ff1ac288552738dcbb95edc0d995) (S6110, from the archived tiling-machine packet).

Given a labelled directed tournament and each nontrivial used-set S, define A_S from possible Hamilton-prefix endpoints to possible Hamilton-suffix starts, entry 1 iff the endpoint beats the start. Each accepted permutation crosses that cut at exactly one named edge.

Forward: every trimmed NFA state carries one unique used set, since any common suffix completes every prefix reaching it to a permutation. Restrict its prefix/suffix rectangle to chosen representatives for each endpoint/start. All rectangles cover A_S exactly. Thus state count ≥2+Σ Boolean rank(A_S).

Reverse: choose minimum local rectangle covers independently. Each rectangle gives a state; from S to S+x permit a transition on x iff x is in the first rectangle's start shore and the next rectangle's endpoint shore. Those physically named x's make arbitrary minimum covers globally compatible. Hence equality holds without a separate coherence constraint. Complete DFA size is 3+Σ distinct nonzero rows.

This is a reversible optimum-preserving translation between two **finite** problems. It does not assert that the integer Hamilton path count determines the language, that a Boolean factorization is a linear Smith decomposition, or that arbitrary local covers in arithmetic geometry glue. First nontrivial nondeterministic savings at size six; the sentinel family of height 2^m+1 has exactly 3·2^m+m+1 NFA states, no live compression.
