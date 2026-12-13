# Bounded anchor-free orbit polygons do not recover Paley split type

This is a boundary in the [Frobenius/tournament](a5-switching-tournament-frame.md) dictionary, not a restriction on the full signed permutation matrix. The class observable here is split versus nonsplit **eigenline type** of a semisimple projective matrix over F_q, not complete splitting of a rational prime in a number field.

Three quartets in the orbit, at indices (0,1,2,3), (0,1,2,4), and (0,2,4,6), are equivalent to three quadratic characters of consecutive shifts of the squared determinant-one trace. All eight sign triples occur with both eigenline types at every prime q≡3 mod 4 with q≥107; the last failing prime is 103. More generally no fixed menu of bounded-offset even orbit polygons can recover eigenline type over all large finite fields of sufficiently large characteristic. Its character-polynomial squareclasses are unramified at trace ±2; the discriminant squareclass is independent there, and character-sum estimates give both answers for every consistent local pattern. This does not apply to growing-offset power queries, anchored eigenpoint data, or a full-matrix orbital statistic.

[Proof, sharp prime cutoff and exact replay](https://github.com/eliottcassidy2000/math/blob/8eb3f50c38dba6571aca5c3d7d4c852891dfc289/research/paley-orbit-holonomy-bounded-step-split-blindness.md).

**Characteristic-sized read.** A closed walk that may revisit vertices, with one step p and p steps −1, has sign −χ(t²−4) in characteristic p≡3 mod 4. The key factor U_(p−1) is (t²−4)^((p−1)/2). This explains exactly how leaving the fixed-offset regime can reveal the discriminant. [Amended proof](https://github.com/eliottcassidy2000/math/blob/main/research/paley-orbit-holonomy-bounded-step-split-blindness.md).
